* [Home](../wiki)
* [Cables](../wiki/Cables#Cables)
* [Wireless Power](../wiki/Wireless-Power#Wireless-Power)
  * [Kit (Power Transmitter Omni)](../wiki/Wireless-Power#kit-power-transmitter-omni)
    * [Structure (Power Transmitter Omni)](../wiki/Wireless-Power#structure-power-transmitter-omni)
  * [Kit (Power Transmitter)](../wiki/Wireless-Power#kit-power-transmitter)
    * [Structure (Microwave Power Transmitter)](../wiki/Wireless-Power#structure-microwave-power-transmitter)
    * [Structure (Microwave Power Receiver)](../wiki/Wireless-Power#structure-microwave-power-receiver)

------------------------------------------------------------------------------------------------------------------------------------

# Wireless Power

------------------------------------------------------------------------------------------------------------------------------------

## Kit (Power Transmitter Omni)
| Kit (Power Transmitter Omni) |||
| --- | --- | --- | 
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Electrical/ItemKitPowerTransmitterOmni.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔  <!--✅20.11.2023✅-->
| Nameable    | ❌ <!--✅20.11.2023✅-->
| Prefab Hash | -831211676
| Prefab Name | ItemKitPowerTransmitterOmni
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 10 
| [Class](../wiki/Item-Classes)                        | None | 0 <!--✅28.12.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1 <!--✅28.12.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time                                       |     | 
| Energy                                     | 500 | 
| [Gold `Au`](../wiki/Reagents#Gold-au-)     | 4g  | 4g |
| [Copper `Cu`](../wiki/Reagents#copper-cu-) | 8g  | 8g |
| [Steel](../wiki/Reagents#Steel)            | 4g  | 4g |

------------------------------------------------------------------------------------------------------------------------------------

### Structure (Power Transmitter Omni)  
* []()<details><summary>Has a max range of 15m (7.5 frames).</summary>    
  ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/OmniChargerRange800x800.png)</details>  
* []()<details><summary>Has high energy loss rate, And loses efficiency with distance.</summary>
  ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/OmniChargerGraph.PNG)   
  $Total Power = Device Power Use + Power Loss $   
  $Power Loss = {(Device Power Use \times Distance Multiplier)} +10$  
  ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/OmniChargerDistance.PNG)</details>  
* Uses a constant 300W per [wireless battery](../wiki/Batteries#wireless) when charging a at full speed, +10W idle.
   * The battery charge rate drops when close to 100% charge.

| Power Transmitter Omni |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Structure%20Omni%20Transmitter.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ <!--✅20.11.2023✅-->
| Nameable    | ✔ <!--✅20.11.2023✅-->
| Prefab Hash | -327468845
| Prefab Name | StructurePowerTransmitterOmni
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃  |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃  |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Power Transmitter Omni)](#kit-power-transmitter-omni) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 10W               | 2000W
| Heat Generation                   | 2W                | 400W

| Placement        |||Dimensions ||
|------------------|-|-|-|-|
| Snapping         | Small Grid|| Length | 1
| Rotation         | Horizontal Only|| Height  | 2
| Required Support | None || Width | 1
<details><summary>Show Dimensions:</summary>    

```stl
solid cube
  facet normal 0.0 0.0 1.0 //Bottom, OK
    outer loop vertex 0.0 0.0 0.0 vertex 2.5 2.5 0.0 vertex 2.5 0.0 0.0 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Bottom, OK
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 2.5 0.0 vertex 2.5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top, OK
    outer loop vertex 0.0 0.0 5 vertex 2.5 0.0 5 vertex 2.5 2.5 5 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top, OK
    outer loop vertex 0.0 0.0 5 vertex 2.5 2.5 5 vertex 0.0 2.5 5 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //One of the sides 1, OK
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 0.0 5 vertex 0.0 2.5 0.0 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //One of the sides 1, OK
    outer loop vertex 0.0 0.0 5 vertex 0.0 2.5 5 vertex 0.0 2.5 0.0 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //One of the sides 2, OK
    outer loop vertex 2.5 0.0 0.0 vertex 2.5 2.5 0.0 vertex 2.5 0.0 5 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //One of the sides 2, OK
    outer loop vertex 2.5 0.0 5 vertex 2.5 2.5 0.0 vertex 2.5 2.5 5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //One of the sides 3, OK
    outer loop vertex 0.0 0.0 0.0 vertex 2.5 0.0 0.0 vertex 0.0 0.0 5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //One of the sides 3, OK
    outer loop vertex 0.0 0.0 5 vertex 2.5 0.0 0.0 vertex 2.5 0.0 5 endloop
  endfacet
  facet normal 0.0 1.0 0.0 // Side 4, OK
    outer loop vertex 0.0 2.5 0.0 vertex 0.0 2.5 5 vertex 2.5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 1.0 0.0 // Side 4, OK
    outer loop vertex 0.0 2.5 5 vertex 2.5 2.5 5 vertex 2.5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Power Indicator
    outer loop vertex 2.5 -2.5 1.25 vertex 1.25 0 1.25 vertex 0 -2.5 1.25 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Data Indicator
    outer loop vertex 2.5 2.5 1.25 vertex 1.25 3.75 1.25 vertex 0 2.5 1.25 endloop
  endfacet
endsolid
```
</details>

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                        | bool   | 0          | 1          | ✔    | ❌   | 
| [Error](../wiki/Logic-Types#Error)                        | bool   | 0          | 1          | ✔    | ❌   |
| [On](../wiki/Logic-Types#On)                              | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)        | float  | -1         | 2000       | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | -327468845 | -327468845 | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#ReferenceId)            | int    |            |            | ✔    | ❌   |

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Data                    | 0
| Power Input             | 1

------------------------------------------------------------------------------------------------------------------------------------

## Kit (Power Transmitter)
| Kit (Power Transmitter) |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Electrical/ItemKitPowerTransmitter.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔   <!--✅20.11.2023✅-->
| Nameable    | ❌  <!--✅20.11.2023✅-->
| Prefab Hash | 291368213
| Prefab Name | ItemKitPowerTransmitter
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 10 
| [Class](../wiki/Item-Classes)                        | None | 0 <!--✅28.12.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1 <!--✅28.12.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time                                       |     | 
| Energy                                     | 500 | 
| [Gold `Au`](../wiki/Reagents#Gold-au-)     | 5g  | 5g |
| [Copper `Cu`](../wiki/Reagents#copper-cu-) | 7g  | 7g |
| [Steel](../wiki/Reagents#Steel)            | 3g  | 3g |

------------------------------------------------------------------------------------------------------------------------------------

### Structure (Microwave Power Transmitter)  

> The [Norsec](../wiki/Factions#norsec) Wireless Power Transmitter is an uni-directional, A-to-B, far field microwave electrical transmission system.The rotatable base transmitter delivers a narrow, non-lethal microwave beam to a dedicated base receiver.
>
> The transmitter must be aligned to the base station in order to transmit any power. The brightness of the transmitter's collimator arc provides an indication of transmission intensity. Note that there is an attrition over longer ranges, so the unit requires more power over greater distances to deliver the same output.

* Use a [wrench](../wiki/Tools#Wrenches) or logic to rotate.
* Has a max range of 500m (250 frames).   
* Has a maximum of 5000W of transmitting power.
* []()<details><summary>More power is lost the greater the distance between transmitter and receiver.</summary>    
  * Past 500m (250 Frames) the losses are greater than the maximum transmitted power, Meaning 0W makes it to the receiver.  
  $Power Loss Approximation = 23.7 + 3.94\times d + -0.025\times d^2 + 0.000228\times d^3 + -0.000000308\times d^4 $  
  ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/PowerTransmitterLossesGraph.PNG)
* []()<details><summary>180° on the vertical axis is straight up and 0° is straight down. 90° horizontal is right and 270° is left.</summary>    
  ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/NAVOrbs/PowerTransmitterAndReciever.png)

| Microwave Power Transmitter |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Electrical/StructurePowerTransmitter_BuildState2.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ <!--✅20.11.2023✅-->
| Nameable    | ✔ <!--✅20.11.2023✅-->
| Prefab Hash | -65087121
| Prefab Name | StructurePowerTransmitter
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature | 100℃  |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃  |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Power Transmitter)](#kit-power-transmitter) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
| Upgrade Cost | [Iron Sheets](../wiki/Materials#iron-sheets) | 2
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
| Upgrade Cost | [Electronic Parts](../wiki/Materials#electronic-parts) | 3
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         |                   | 
| Heat Generation                   |                   | 

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 3
|Rotation| Horizontal Only|| Height  | 3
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
  facet normal 0.0 0.0 -1.0 //data
    outer loop vertex 9 3.75 1.25 vertex 7.5 5 1.25 vertex 7.5 2.5 1.25 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //power
    outer loop vertex 0 3.75 1.25 vertex -2.5 5 1.25 vertex -2.5 2.5 1.25 endloop
  endfacet
endsolid
```
</details>

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min        | Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                        | bool   | 0          | 1          | ✔    | ❌   | 
| [Mode](../wiki/Logic-Types#Mode)                          | int    | 0          | 1          | ✔    | ❌   |
| [Error](../wiki/Logic-Types#Error)                        | bool   | 0          | 1          | ✔    | ❌   |
| [Charge](../wiki/Logic-Types#Charge)                      | float  | 0          |            | ✔    | ❌   | 
| [Horizontal](../wiki/Logic-Types#Horizontal)              | float  | 0          | 360        | ✔    | ✔    | 
| [Vertical](../wiki/Logic-Types#Vertical)                  | float  | 0          | 180        | ✔    | ✔    | 
| [PowerPotential](../wiki/Logic-Types#PowerPotential)      | float  | 0          |            | ✔    | ❌   |
| [PowerActual](../wiki/Logic-Types#PowerActual)            | float  | 0          |            | ✔    | ❌   |
| [On](../wiki/Logic-Types#On)                              | bool   | 0          | 1          | ✔    | ✔    |
| [RequiredPower](../wiki/Logic-Types#RequiredPower)        | float  | 0          |            | ✔    | ❌   |
| [PositionX](../wiki/Logic-Types#PositionX)                | float  |            |            | ✔    | ❌   |
| [PositionY](../wiki/Logic-Types#PositionY)                | float  |            |            | ✔    | ❌   |
| [PositionZ](../wiki/Logic-Types#PositionZ)                | float  |            |            | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | -65087121  | -65087121  | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#ReferenceId)            | int    |            |            | ✔    | ❌   |

| [Mode](../wiki/Logic-Types#mode) |Name| Description    |
| ---- | -------- |-----------------------------------------|
| 0    | Unlinked | Not aligned.
| 1    | Linked   | Aligned.

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Data                    | 0
| Power Input             | 1

------------------------------------------------------------------------------------------------------------------------------------

### Structure (Microwave Power Receiver)  

> The [Norsec](../wiki/Factions#norsec) Wireless Power Transmitter is an uni-directional, A-to-B, far field microwave electrical transmission system.The rotatable base transmitter delivers a narrow, non-lethal microwave beam to a dedicated base receiver.
>
> The transmitter must be aligned to the base station in order to transmit any power. The brightness of the transmitter's collimator arc provides an indication of transmission intensity. Note that there is an attrition over longer ranges, so the unit requires more power over greater distances to deliver the same output.

* Use a [wrench](../wiki/Tools#Wrenches) or logic to rotate.
* []()<details><summary>180° on the vertical axis is straight up and 0° is straight down. 90° horizontal is right and 270° is left.</summary>    
  ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/NAVOrbs/PowerTransmitterAndReciever.png)

| Microwave Power Receiver |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Electrical/StructurePowerTransmitterReceiver_BuildState2.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ <!--✅20.11.2023✅-->
| Nameable    | ✔ <!--✅20.11.2023✅-->
| Prefab Hash | 1195820278
| Prefab Name | StructurePowerTransmitterReceiver
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃  |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃  |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Power Transmitter)](#kit-power-transmitter) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
| Upgrade Cost | [Iron Sheets](../wiki/Materials#iron-sheets) | 2
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
| Upgrade Cost | [Electronic Parts](../wiki/Materials#electronic-parts) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         |                   | 
| Heat Generation                   |                   | 

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 3
|Rotation| Horizontal Only|| Height  | 3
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
  facet normal 0.0 0.0 -1.0 //data
    outer loop vertex 9 3.75 1.25 vertex 7.5 5 1.25 vertex 7.5 2.5 1.25 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //power
    outer loop vertex -2.5 3.75 1.25 vertex 0 2.5 1.25 vertex 0 5 1.25 endloop
  endfacet
endsolid
```
</details>

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                        | bool   | 0          | 1          | ✔    | ❌   | 
| [Mode](../wiki/Logic-Types#Mode)                          | int    | 0          | 1          | ✔    | ❌   |
| [Error](../wiki/Logic-Types#Error)                        | bool   | 0          | 1          | ✔    | ❌   |
| [Charge](../wiki/Logic-Types#Charge)                      | float  | 0          |            | ✔    | ❌   | 
| [Horizontal](../wiki/Logic-Types#Horizontal)              | float  | 0          | 360        | ✔    | ✔    | 
| [Vertical](../wiki/Logic-Types#Vertical)                  | float  | 0          | 180        | ✔    | ✔    | 
| [PowerPotential](../wiki/Logic-Types#PowerPotential)      | float  | 0          |            | ✔    | ❌   |
| [PowerActual](../wiki/Logic-Types#PowerActual)            | float  | 0          |            | ✔    | ❌   |
| [On](../wiki/Logic-Types#On)                              | bool   | 0          | 1          | ✔    | ✔    |
| [RequiredPower](../wiki/Logic-Types#RequiredPower)        | float  | 0          |            | ✔    | ❌   |
| [PositionX](../wiki/Logic-Types#PositionX)                | float  |            |            | ✔    | ❌   |
| [PositionY](../wiki/Logic-Types#PositionY)                | float  |            |            | ✔    | ❌   |
| [PositionZ](../wiki/Logic-Types#PositionZ)                | float  |            |            | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | 1195820278 | 1195820278 | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#ReferenceId)            | int    |            |            | ✔    | ❌   |

| [Mode](../wiki/Logic-Types#mode) |Name| Description    |
| ---- | -------- |-----------------------------------------|
| 0    | Unlinked | Not aligned.
| 1    | Linked   | Aligned.

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Data                    | 0
| Power Output            | 1

------------------------------------------------------------------------------------------------------------------------------------

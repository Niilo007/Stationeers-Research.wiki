* [Home](../wiki)
* [Lights](../wiki/Lights#Lights)
  * [Kit (Lights)](../wiki/Lights#kit-Lights)
    * [Structure (Wall Light)](../wiki/Lights#Structure-Wall-Light)
    * [Structure (LED)](../wiki/Lights#structure-led)
    * [Structure (Wall Light (Long))](../wiki/Lights#structure-wall-light-long)
    * [Structure (Wall Light (Long Angled))](../wiki/Lights#structure-wall-light-long-angled)
    * [Structure (Wall Light (Long Wide))](../wiki/Lights#structure-wall-light-long-Wide)
    * [Structure (Diode Slide)](../wiki/Lights#structure-diode-slide)
    * [Structure (Wall Light (Battery))](../wiki/Lights#structure-wall-light-battery)
    * [Structure (Light Round)](../wiki/Lights#structure-light-round)
    * [Structure (Light Round (Angled))](../wiki/Lights#structure-light-round-Angled)
    * [Structure (Light Round (Small))](../wiki/Lights#structure-light-round-small)
  * [Kit (Flashing Light)](../wiki/Lights#kit-Flashing-Light)
    * [Structure (Flashing Light)](../wiki/Lights#Structure-Flashing-Light)

------------------------------------------------------------------------------------------------------------------------------------------------------

# Lights

![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/Lights.png)

------------------------------------------------------------------------------------------------------------------------------------------------------

## Kit (Lights)

| Kit (Lights) |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Light/ItemWallLight.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔   <!--✅Confirmed 13.11.2023✅-->
| Nameable    | ❌  <!--✅Confirmed 13.11.2023✅-->
| Prefab Hash | 1108423476
| Prefab Name | ItemWallLight
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 10
| [Class](../wiki/Item-Classes)                        | None | 0 <!--✅Confirmed 13.11.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1 <!--✅Confirmed 13.11.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In |  [Autolathe T1](../wiki/Fabricators#structure-autolathe) | [Autolathe T2](../wiki/Fabricators#structure-autolathe) |[Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer) |
| --- | --- | --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState4.png "Autolathe T1")](../wiki/Fabricators#structure-autolathe)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState5.png "Autolathe T2")](../wiki/Fabricators#structure-autolathe)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time                                           |      | 
| Energy                                         | $\text{\textcolor{red}{500}}$ |      | $\text{\textcolor{green}{10}}$
| [Iron `Fe`](../wiki/Reagents#iron-fe-)         | 1g   | 1g   | 1g   | 1g 
| [Copper `Cu`](../wiki/Reagents#Copper-Cu-)     | 2g   | 2g   | 2g   | 2g 
| [Silicon `Si`](../wiki/Reagents#Silicon-Si-)   | $\text{\textcolor{red}{1g}}$   | $\text{\textcolor{red}{1g}}$   | 

------------------------------------------------------------------------------------------------------------------------------------------------------

### Structure (Wall Light)

| Wall Light |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Light/StructureWallLight.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ <!--✅Confirmed 13.11.2023✅-->
| Nameable    | ✔ <!--✅Confirmed 13.11.2023✅-->
| Prefab Hash | -1860064656
| Prefab Name | StructureWallLight
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA  | <!-- ℃-->
| [Autoignition](../wiki/Autoignition) Temperature | NA  | <!-- ℃-->
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Lights)](#kit-Lights) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 50W               | 50W
| Heat Generation                   | 10W               | 10W

| Placement       |            | | Dimensions |    |
|-----------------|------------|-|------------|----|
| Snapping        | Small Grid | | Length     | 1
| Rotation        | Any        | | Height     | 1
| Required Support| Wall       | | Width      | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type | Min| Max        | Read | Write | Device Specific Behaviours           |
| --------------------------------------------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                        | bool   | 0          | 1          | ✔    | ❌   | 
| [Lock](../wiki/Logic-Types#Lock)                          | bool   | 0          | 1          | ✔    | ✔    | 
| [On](../wiki/Logic-Types#on)                              | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)        | int    | -1         | 50         | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | -1860064656| -1860064656| ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#ReferenceId)            | int    |            |            | ✔    | ❌   |

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Power And Data          | 0

------------------------------------------------------------------------------------------------------------------------------------------------------

### Structure (LED)

| LED |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Light/StructureDiode.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ❌ <!--✅Confirmed 13.11.2023✅-->
| Nameable    | ✔  <!--✅Confirmed 13.11.2023✅-->
| Prefab Hash | 1944485013
| Prefab Name | StructureDiode
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 700℃  | <!-- ℃-->
| [Autoignition](../wiki/Autoignition) Temperature | 1200℃ | <!-- ℃-->
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Lights)](#kit-Lights) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 25W               | 25W
| Heat Generation                   | 5W                | 5W

| Placement       |            | | Dimensions |    |
|-----------------|------------|-|------------|----|
| Snapping        | Small Grid | | Length     | 1
| Rotation        | Any        | | Height     | 1
| Required Support| Wall       | | Width      | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type| Min| Max        | Read | Write | Device Specific Behaviours           |
| --------------------------------------------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                        | bool   | 0          | 1          | ✔    | ❌   | 
| [Lock](../wiki/Logic-Types#Lock)                          | bool   | 0          | 1          | ✔    | ✔    | 
| [On](../wiki/Logic-Types#on)                              | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)        | int    | -1         | 25         | ✔    | ❌   |
| [Color](../wiki/Logic-Types#Color)                        | int    | 0          | 11         | ✔    | ✔    | Light color.
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | 1944485013 | 1944485013 | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#ReferenceId)            | int    |            |            | ✔    | ❌   |

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Power And Data          | 0

------------------------------------------------------------------------------------------------------------------------------------------------------

### Structure (Wall Light (Long))

| Wall Light (Long) |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Light/StructureLightLong.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ <!--✅Confirmed 13.11.2023✅-->
| Nameable    | ✔ <!--✅Confirmed 13.11.2023✅-->
| Prefab Hash | 797794350
| Prefab Name | StructureLightLong
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA  | <!-- ℃-->
| [Autoignition](../wiki/Autoignition) Temperature | NA  | <!-- ℃-->
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Lights)](#kit-Lights) | 1 
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills) <!--✅Confirmed 13.11.2023✅-->
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 50W               | 50W
| Heat Generation                   | 10W               | 10W

| Placement       |            | | Dimensions |    |
|-----------------|------------|-|------------|----|
| Snapping        | Small Grid | | Length     | 1
| Rotation        | Any        | | Height     | 1
| Required Support| Wall       | | Width      | 3

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type | Min| Max        | Read | Write | Device Specific Behaviours           |
| --------------------------------------------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                        | bool   | 0          | 1          | ✔    | ❌   | 
| [Lock](../wiki/Logic-Types#Lock)                          | bool   | 0          | 1          | ✔    | ✔    | 
| [On](../wiki/Logic-Types#on)                              | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)        | int    | -1         | 50         | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | 797794350  | 797794350  | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#ReferenceId)            | int    |            |            | ✔    | ❌   |

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Power And Data          | 0

------------------------------------------------------------------------------------------------------------------------------------------------------

### Structure (Wall Light (Long Angled))

| Wall Light (Long Angled) |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Light/StructureLightLongAngled.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ <!--✅Confirmed 13.11.2023✅-->
| Nameable    | ✔ <!--✅Confirmed 13.11.2023✅-->
| Prefab Hash | 1847265835
| Prefab Name | StructureLightLongAngled
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA  | <!-- ℃-->
| [Autoignition](../wiki/Autoignition) Temperature | NA  | <!-- ℃-->
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Lights)](#kit-Lights) | 1 
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills) <!--✅Confirmed 13.11.2023✅-->
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 50W               | 50W
| Heat Generation                   | 10W               | 10W

| Placement       |            | | Dimensions |    |
|-----------------|------------|-|------------|----|
| Snapping        | Small Grid | | Length     | 1
| Rotation        | Any        | | Height     | 1
| Required Support| Wall       | | Width      | 3

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type | Min| Max        | Read | Write | Device Specific Behaviours           |
| --------------------------------------------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                        | bool   | 0          | 1          | ✔    | ❌   | 
| [Lock](../wiki/Logic-Types#Lock)                          | bool   | 0          | 1          | ✔    | ✔    | 
| [On](../wiki/Logic-Types#on)                              | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)        | int    | -1         | 50         | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | 1847265835 | 1847265835 | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#ReferenceId)            | int    |            |            | ✔    | ❌   |

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Power And Data          | 0

------------------------------------------------------------------------------------------------------------------------------------------------------

### Structure (Wall Light (Long Wide))

| Wall Light (Long Wide) |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Light/StructureLightLongWide.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ <!--✅Confirmed 13.11.2023✅-->
| Nameable    | ✔ <!--✅Confirmed 13.11.2023✅-->
| Prefab Hash | 555215790
| Prefab Name | StructureLightLongWide
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA  | <!-- ℃-->
| [Autoignition](../wiki/Autoignition) Temperature | NA  | <!-- ℃-->
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Lights)](#kit-Lights) | 1 
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills) <!--✅Confirmed 13.11.2023✅-->
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 50W               | 50W
| Heat Generation                   | 10W               | 10W

| Placement       |            | | Dimensions |    |
|-----------------|------------|-|------------|----|
| Snapping        | Small Grid | | Length     | 1
| Rotation        | Any        | | Height     | 1
| Required Support| Wall       | | Width      | 3

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type | Min| Max        | Read | Write | Device Specific Behaviours           |
| --------------------------------------------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                        | bool   | 0          | 1          | ✔    | ❌   | 
| [Lock](../wiki/Logic-Types#Lock)                          | bool   | 0          | 1          | ✔    | ✔    | 
| [On](../wiki/Logic-Types#on)                              | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)        | int    | -1         | 50         | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | 555215790  | 555215790  | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#ReferenceId)            | int    |            |            | ✔    | ❌   |

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Power And Data          | 0

------------------------------------------------------------------------------------------------------------------------------------------------------

### Structure (Diode Slide)

| Diode Slide |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Light/StructureDiodeSlide.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔  <!--✅Confirmed 13.11.2023✅-->
| Nameable    | ✔  <!--✅Confirmed 13.11.2023✅-->
| Prefab Hash | 576516101
| Prefab Name | StructureDiodeSlide
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃  | <!-- ℃-->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃  | <!-- ℃-->
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Lights)](#kit-Lights) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 25W               | 25W
| Heat Generation                   | 5W                | 5W

| Placement       |            | | Dimensions |    |
|-----------------|------------|-|------------|----|
| Snapping        | Small Grid | | Length     | 1
| Rotation        | Any        | | Height     | 1
| Required Support| Wall       | | Width      | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type| Min| Max        | Read | Write | Device Specific Behaviours           |
| --------------------------------------------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                        | bool   | 0          | 1          | ✔    | ❌   | 
| [Lock](../wiki/Logic-Types#Lock)                          | bool   | 0          | 1          | ✔    | ✔    | 
| [Setting](../wiki/Logic-Types#Setting)                    | float  |            |            | ✔    | ✔    | Slide position. (0 - 1), 0 = Fully red, 0.5 = Midpoint.
| [On](../wiki/Logic-Types#on)                              | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)        | int    | -1         | 25         | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | 576516101  | 576516101  | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#ReferenceId)            | int    |            |            | ✔    | ❌   |

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Power And Data          | 0


------------------------------------------------------------------------------------------------------------------------------------------------------

### Structure (Wall Light (Battery))

* When connected to power, will try to keep the battery charged.
  * The battery will charge with the light on or off.
* Will use the charge stored in the battery if the grid doesn't have enough power to keep the light on.
* [Wireless batteries](../wiki/Batteries#wireless) can be charged remotely while inside the slot.

| Wall Light (Battery) |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Light/StructureWallLightBattery.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔  <!--✅Confirmed 13.11.2023✅-->
| Nameable    | ✔  <!--✅Confirmed 13.11.2023✅-->
| Prefab Hash | -1306415132
| Prefab Name | StructureWallLightBattery
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃  | <!-- ℃-->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃  | <!-- ℃-->
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Lights)](#kit-Lights) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills) <!--✅Confirmed 13.11.2023✅-->
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 25W               | 25W
| Heat Generation                   | 5W                | 5W

| Placement       |            | | Dimensions |    |
|-----------------|------------|-|------------|----|
| Snapping        | Small Grid | | Length     | 1
| Rotation        | Any        | | Height     | 1
| Required Support| Wall       | | Width      | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type| Min| Max        | Read | Write | Device Specific Behaviours           |
| --------------------------------------------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                        | bool   | 0          | 1          | ✔    | ❌   | 
| [Lock](../wiki/Logic-Types#Lock)                          | bool   | 0          | 1          | ✔    | ✔    | 
| [On](../wiki/Logic-Types#on)                              | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)        | int    | -1         | -1         | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | -1306415132| -1306415132| ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#ReferenceId)            | int    |            |            | ✔    | ❌   |

|Slot| Name | [Class](../wiki/Item-Classes)| Icon |
|----|------|------------------------------|------|
| 0  |Battery|[Battery](../wiki/Batteries)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Battery%2070x70.png)|

| [Logic Slots](../wiki/Logic-Types#slot-logic-variables)| Type   | Min        | Max        | Read | Write |Slots| Device Specific Behaviours|
| ------------------------------------------------------ | ------ | ---------- | ---------- | ---- | ----- | --- | --------------------------|
| [Occupied](../wiki/Logic-Types#occupied)               | bool   | 0          | 1          | ✔    | ❌   | 0
| [OccupantHash](../wiki/Logic-Types#occupanthash)       | int    |            |            | ✔    | ❌   | 0
| [Quantity](../wiki/Logic-Types#quantity-1)             |        | 0          |            | ✔    | ❌   | 0
| [Damage](../wiki/Logic-Types#damage)                   | float  | 0          | 1          | ✔    | ❌   | 0
| [Charge](../wiki/Logic-Types#charge-1)                 | float  | 0          |            | ✔    | ❌   | 0
| [ChargeRatio](../wiki/Logic-Types#chargeratio)         | float  | 0          | 1          | ✔    | ❌   | 0
| [Class](../wiki/Logic-Types#class) [<sup>?</sup>](../wiki/Item-Classes) | int    | 0          | 34         | ✔    | ❌   | 0
| [MaxQuantity](../wiki/Logic-Types#maxquantity)         |        | 0          |            | ✔    | ❌   | 0
| [PrefabHash](../wiki/Logic-Types#prefabhash-1)         | int    |            |            | ✔    | ❌   | 0
| [SortingClass](../wiki/Logic-Types#sortingclass) [<sup>?</sup>](../wiki/Item-Classes#sorting-classes)| int    |0|7| ✔    | ❌   | 0

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Power And Data          | 0

------------------------------------------------------------------------------------------------------------------------------------------------------

### Structure (Light Round)

| Light Round|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Light/StructureLightRound.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ <!--✅Confirmed 13.11.2023✅-->
| Nameable    | ✔ <!--✅Confirmed 13.11.2023✅-->
| Prefab Hash | 1514476632
| Prefab Name | StructureLightRound
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃  | <!-- ℃-->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃  | <!-- ℃-->
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Lights)](#kit-Lights) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills) <!--✅Confirmed 13.11.2023✅-->
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 50W               | 50W
| Heat Generation                   | 10W               | 10W

| Placement       |            | | Dimensions |    |
|-----------------|------------|-|------------|----|
| Snapping        | Small Grid | | Length     | 1
| Rotation        | Any        | | Height     | 1
| Required Support| Wall       | | Width      | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type | Min| Max        | Read | Write | Device Specific Behaviours           |
| --------------------------------------------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                        | bool   | 0          | 1          | ✔    | ❌   | 
| [Lock](../wiki/Logic-Types#Lock)                          | bool   | 0          | 1          | ✔    | ✔    | 
| [On](../wiki/Logic-Types#on)                              | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)        | int    | -1         | 50         | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | 1514476632 | 1514476632 | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#ReferenceId)            | int    |            |            | ✔    | ❌   |

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Power And Data          | 0

------------------------------------------------------------------------------------------------------------------------------------------------------

### Structure (Light Round (Angled))

| Light Round (Angled)|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Light/StructureLightRoundAngled.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ <!--✅Confirmed 13.11.2023✅-->
| Nameable    | ✔ <!--✅Confirmed 13.11.2023✅-->
| Prefab Hash | 1592905386
| Prefab Name | StructureLightRoundAngled
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃  | <!-- ℃-->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃  | <!-- ℃-->
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Lights)](#kit-Lights) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills) <!--✅Confirmed 13.11.2023✅-->
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 50W               | 50W
| Heat Generation                   | 10W               | 10W

| Placement       |            | | Dimensions |    |
|-----------------|------------|-|------------|----|
| Snapping        | Small Grid | | Length     | 1
| Rotation        | Any        | | Height     | 1
| Required Support| Wall       | | Width      | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type | Min| Max        | Read | Write | Device Specific Behaviours           |
| --------------------------------------------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                        | bool   | 0          | 1          | ✔    | ❌   | 
| [Lock](../wiki/Logic-Types#Lock)                          | bool   | 0          | 1          | ✔    | ✔    | 
| [On](../wiki/Logic-Types#on)                              | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)        | int    | -1         | 50         | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | 1592905386 | 1592905386 | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#ReferenceId)            | int    |            |            | ✔    | ❌   |

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Power And Data          | 0

------------------------------------------------------------------------------------------------------------------------------------------------------

### Structure (Light Round (Small))

| Light Round (Small)|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Light/StructureLightRoundSmall.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ <!--✅Confirmed 13.11.2023✅-->
| Nameable    | ✔ <!--✅Confirmed 13.11.2023✅-->
| Prefab Hash | 1436121888
| Prefab Name | StructureLightRoundSmall
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃  | <!-- ℃-->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃  | <!-- ℃-->
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Lights)](#kit-Lights) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills) <!--✅Confirmed 13.11.2023✅-->
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 50W               | 50W
| Heat Generation                   | 10W               | 10W

| Placement       |            | | Dimensions |    |
|-----------------|------------|-|------------|----|
| Snapping        | Small Grid | | Length     | 1
| Rotation        | Any        | | Height     | 1
| Required Support| Wall       | | Width      | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type | Min| Max        | Read | Write | Device Specific Behaviours           |
| --------------------------------------------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                        | bool   | 0          | 1          | ✔    | ❌   | 
| [Lock](../wiki/Logic-Types#Lock)                          | bool   | 0          | 1          | ✔    | ✔    | 
| [On](../wiki/Logic-Types#on)                              | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)        | int    | -1         | 50         | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | 1436121888 | 1436121888 | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#ReferenceId)            | int    |            |            | ✔    | ❌   |

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Power And Data          | 0

------------------------------------------------------------------------------------------------------------------------------------------------------

## Kit (Flashing Light)

| Kit (Flashing Light) |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Logic/ItemFlashingLight.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔   <!--✅Confirmed 13.11.2023✅-->
| Nameable    | ❌  <!--✅Confirmed 13.11.2023✅-->
| Prefab Hash | -2107840748
| Prefab Name | ItemFlashingLight
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 5
| [Class](../wiki/Item-Classes)                        | None | 0 <!--✅Confirmed 13.11.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1 <!--✅Confirmed 13.11.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 400℃  |
| [Autoignition](../wiki/Autoignition) Temperature | 1200℃ |

| Made In |[Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer) |
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time                                           |      |
| Energy                                         | 100  |
| [Iron `Fe`](../wiki/Reagents#iron-fe-)         | 2g   | 2g  
| [Copper `Cu`](../wiki/Reagents#Copper-Cu-)     | 3g   | 3g   

------------------------------------------------------------------------------------------------------------------------------------------------------

### Structure (Flashing Light)

> Few objects or ideas are as clearly and transparently named as the Flashing Light, although fans of scrupulous accuracy have been known to refer to it by its full, official title: 'Default Yellow Flashing Light'.

| Flashing Light |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Logic/StructureFlashingLight.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ <!--✅Confirmed 13.11.2023✅-->
| Nameable    | ✔ <!--✅Confirmed 13.11.2023✅-->
| Prefab Hash | -1535893860
| Prefab Name | StructureFlashingLight
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA  | <!-- ℃-->
| [Autoignition](../wiki/Autoignition) Temperature | NA  | <!-- ℃-->
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Flashing Light)](#kit-Flashing-Light) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills) <!--✅Confirmed 13.11.2023✅-->
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 50W               | 50W
| Heat Generation                   | 10W               | 10W

| Placement       |            | | Dimensions |    |
|-----------------|------------|-|------------|----|
| Snapping        | Small Grid | | Length     | 1
| Rotation        | Any        | | Height     | 1
| Required Support| Wall       | | Width      | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type | Min| Max        | Read | Write | Device Specific Behaviours           |
| --------------------------------------------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                        | bool   | 0          | 1          | ✔    | ❌   | 
| [Lock](../wiki/Logic-Types#Lock)                          | bool   | 0          | 1          | ✔    | ✔    | 
| [On](../wiki/Logic-Types#on)                              | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)        | int    | -1         | 50         | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | -1535893860| -1535893860| ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#ReferenceId)            | int    |            |            | ✔    | ❌   |

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Power And Data          | 0

------------------------------------------------------------------------------------------------------------------------------------------------------
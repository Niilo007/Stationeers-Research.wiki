* [Home](../wiki)
* [Helmets](../wiki/Helmets)
* [Glasses](../wiki/Glasses#Glasses)
  * [Night Vision Goggles](../wiki/Glasses#Night-Vision-Goggles)
  * [Sensor Lenses](../wiki/Glasses#Sensor-Lenses)
  * [Glasses](../wiki/Glasses#Glasses)
* [Sensor Processing Units](../wiki/Glasses#Sensor-Processing-Units)
  * [Sensor Processing Unit (Ore Scanner)](../wiki/Glasses#Sensor-Processing-Unit-Ore-Scanner)

------------------------------------------------------------------------------------------------------------------------------------------------

# Glasses

Glasses can be worn in the glasses slot, and serve various functions. Or just for facion.

------------------------------------------------------------------------------------------------------------------------------------------------

## Night Vision Goggles

| Night Vision Goggles |||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Clothing/ItemNVG.gif)| | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Glasses%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | 982514123
| Prefab Name | ItemNVG
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 1 
| [Class](../wiki/Item-Classes#item-classes)           | Glasses  | 27
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Clothing | 5
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ | <!-- 300℃  -->
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 20W               | 20W
| Heat Generation                   | 0W                | 0W

| Made In |[Tool Manufactory T1](../wiki/Fabricators#structure-tool-manufactory) |[Tool Manufactory T2](../wiki/Fabricators#structure-tool-manufactory) |
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureToolManufactory_BuildState4.png "Tool Manufactory T1")](../wiki/Fabricators#structure-tool-manufactory)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureToolManufactory_BuildState5.png "Tool Manufactory T2")](../wiki/Fabricators#structure-tool-manufactory)
| Time                                          |  
| Energy                                        | 2750 | 
| [Steel](../wiki/Reagents#Steel)               | 5g   | 5g
| [Silicon `Si`](../wiki/Reagents#Silicon-si-)  | 5g   | 5g
| [Hastelloy](../wiki/Reagents#Hastelloy)       | 10g  | 10g

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min        | Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                          | bool   | 0          | 1          | ✔    | ❌   | 
| [Lock](../wiki/Logic-Types#Lock)                            | bool   | 0          | 1          | ✔    | ✔    | 
| [On](../wiki/Logic-Types#On)                                | bool   | 0          | 1          | ✔    | ✔    | 

| Slot | Name | [Class](../wiki/Item-Classes) | Icon | 
|------|------|-------------------------------|------|
| 0  |Battery|[Battery](../wiki/Batteries#batteries)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Battery%2070x70.png)||

| [Logic Slots](../wiki/Logic-Types#slot-logic-variables)| Type   | Min        | Max        | Read | Write |Slots| Device Specific Behaviours|
| ----------------------------- | ------ | ---------- | ---------- | ---- | ----- | --------------------------- | ------------|
| [Occupied](../wiki/Logic-Types#Occupied)                           | bool   | 0          | 1          | ✔    | ❌   | 0
| [OccupantHash](../wiki/Logic-Types#OccupantHash)                   | int    |            |            | ✔    | ❌   | 0
| [Quantity](../wiki/Logic-Types#Quantity-1)                         |        | 0          |            | ✔    | ❌   | 0
| [Damage](../wiki/Logic-Types#Damage)                               | float  | 0          | 1          | ✔    | ❌   | 0
| [Charge](../wiki/Logic-Types#Charge-1)                             | int    | 0          |            | ✔    | ❌   | 0
| [ChargeRatio](../wiki/Logic-Types#ChargeRatio)                     | float  | 0          | 1          | ✔    | ❌   | 0
| [Class](../wiki/Logic-Types#Class) [<sup>?</sup>](../wiki/Item-Classes) | int    | 0     | 34         | ✔    | ❌   | 0
| [MaxQuantity](../wiki/Logic-Types#MaxQuantity)                     |        | 0          |            | ✔    | ❌   | 0

------------------------------------------------------------------------------------------------------------------------------------------------

## Sensor Lenses

> These [Norsec](../wiki/Factions#norsec) glasses might not be the most fashionable thing, but when a [Sensor Processing Unit (OreScanner)](#Sensor-Processing-Unit-Ore-Scanner) is inserted, Stationeers can use these handy glasses to x-ray the ground and find ores that are hidden beneath the surface.

| Sensor Lenses |||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Clothing/ItemSensorLenses.gif)| | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Glasses%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | -1176140051
| Prefab Name | ItemSensorLenses
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 1 
| [Class](../wiki/Item-Classes#item-classes)           | Glasses  | 27
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Clothing | 5
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ | <!-- 300℃  -->
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 100W              | 100W
| Heat Generation                   | 0W                | 0W 

| Made In | [Tool Manufactory T2](../wiki/Fabricators#structure-tool-manufactory) |
| --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureToolManufactory_BuildState5.png "Tool Manufactory T2")](../wiki/Fabricators#structure-tool-manufactory)
| Time                                          |  
| Energy                                        | 3500 
| [Steel](../wiki/Reagents#Steel)               | 5g
| [Silicon `Si`](../wiki/Reagents#Silicon-si-)  | 5g
| [Inconel](../wiki/Reagents#Inconel)           | 5g

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min        | Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                          | bool   | 0          | 1          | ✔    | ❌   | 
| [On](../wiki/Logic-Types#On)                                | bool   | 0          | 1          | ✔    | ✔    | 

| Slot | Name | [Class](../wiki/Item-Classes) | Icon | _______ | Slot | Name | [Class](../wiki/Item-Classes) | Icon |
|------|------|-------------------------------|------|---------|------|------|-------------------------------|------|
| 0  |Battery|[Battery](../wiki/Batteries#batteries)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Battery%2070x70.png)|| 1  |Sensor Processing Unit|[Sensor Processing Unit](#Sensor-Processing-Unit-Ore-Scanner)

| [Logic Slots](../wiki/Logic-Types#slot-logic-variables)| Type   | Min        | Max        | Read | Write |Slots| Device Specific Behaviours|
| ----------------------------- | ------ | ---------- | ---------- | ---- | ----- | --------------------------- | ------------|
| [Occupied](../wiki/Logic-Types#Occupied)                           | bool   | 0          | 1          | ✔    | ❌   | 0,1
| [OccupantHash](../wiki/Logic-Types#OccupantHash)                   | int    |            |            | ✔    | ❌   | 0,1
| [Quantity](../wiki/Logic-Types#Quantity-1)                         |        | 0          |            | ✔    | ❌   | 0,1
| [Damage](../wiki/Logic-Types#Damage)                               | float  | 0          | 1          | ✔    | ❌   | 0,1
| [Charge](../wiki/Logic-Types#Charge-1)                             | int    | 0          |            | ✔    | ❌   | 0
| [ChargeRatio](../wiki/Logic-Types#ChargeRatio)                     | float  | 0          | 1          | ✔    | ❌   | 0
| [Class](../wiki/Logic-Types#Class) [<sup>?</sup>](../wiki/Item-Classes) | int    | 0     | 34         | ✔    | ❌   | 0,1
| [MaxQuantity](../wiki/Logic-Types#MaxQuantity)                     |        | 0          |            | ✔    | ❌   | 0,1

------------------------------------------------------------------------------------------------------------------------------------------------

## Glasses

| Glasses |||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Clothing/ItemGlasses.gif)| | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Glasses%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Nameable    | ❌
| Prefab Hash | -1068925231
| Prefab Name | ItemGlasses
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 1 
| [Class](../wiki/Item-Classes#item-classes)           | Glasses  | 27
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Clothing | 5
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ | <!-- 300℃  -->

| Made In |[Tool Manufactory T1](../wiki/Fabricators#structure-tool-manufactory) |[Tool Manufactory T2](../wiki/Fabricators#structure-tool-manufactory) |
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureToolManufactory_BuildState4.png "Tool Manufactory T1")](../wiki/Fabricators#structure-tool-manufactory)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureToolManufactory_BuildState5.png "Tool Manufactory T2")](../wiki/Fabricators#structure-tool-manufactory)
| Time                                          |  
| Energy                                        | 250  | 
| [Iron `Fe`](../wiki/Reagents#Iron-Fe-)        | 15g  | 15g
| [Silicon `Si`](../wiki/Reagents#Silicon-si-)  | 10g  | 10g

------------------------------------------------------------------------------------------------------------------------------------------------

# Sensor Processing Units

Sensor processing units are to be used in the [Sensor Lenses](#Sensor-Lenses).

------------------------------------------------------------------------------------------------------------------------------------------------

## Sensor Processing Unit (Ore Scanner)

> The Sensor Processing unit can be inserted into [Sensor Lenses](#Sensor-Lenses) to reveal underground minerals in a HUD.

| Sensor Processing Unit (Ore Scanner) |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Clothing/ItemSensorProcessingUnitOreScanner.gif)| | 
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔  <!--✅17.11.2023✅-->
| Nameable    | ❌ <!--✅17.11.2023✅-->
| Prefab Hash | -1219128491
| Prefab Name | ItemSensorProcessingUnitOreScanner
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 1 
| [Class](../wiki/Item-Classes#item-classes)           | Sensor Unit | 30 <!--✅17.11.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default     | 0  <!--✅17.11.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ | <!-- 300℃  -->

| Made In |[Tool Manufactory T2](../wiki/Fabricators#structure-tool-manufactory) |
| --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureToolManufactory_BuildState5.png "Tool Manufactory T2")](../wiki/Fabricators#structure-tool-manufactory)
| Time                                          |  
| Energy                                        | 100
| [Iron `Fe`](../wiki/Reagents#Iron-Fe-)        | 5g  
| [Gold `Au`](../wiki/Reagents#gold-au-)        | 5g  
| [Copper `Cu`](../wiki/Reagents#copper-cu-)    | 5g  
| [Silicon `Si`](../wiki/Reagents#Silicon-si-)  | 5g  

------------------------------------------------------------------------------------------------------------------------------------------------
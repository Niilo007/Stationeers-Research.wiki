* [Home](../wiki)
* [Tools](../wiki/Tools)
  * [Tablets](../wiki/Tools#tablets)
    * [Handheld Tablet](../wiki/Tools#handheld-tablet)
    * [Advanced Tablet](../wiki/Tools#advanced-tablet)
* [Cartridges](../wiki/Cartridges#cartridges)
  * [Cartridge (Access Controller)](../wiki/Cartridges#cartridge-access-controller)
  * [Atmos Analyzer](../wiki/Cartridges#atmos-analyzer)
  * [Configuration](../wiki/Cartridges#configuration)
  * [~~eReader~~](../wiki/Cartridges#ereader)
  * [GPS](../wiki/Cartridges#gps)
  * [~~Medical Analyzer~~](../wiki/Cartridges#medical-analyzer)
  * [Network Analyzer](../wiki/Cartridges#network-analyzer)
  * [Ore Scanner](../wiki/Cartridges#ore-scanner)
  * [Ore Scanner (Color)](../wiki/Cartridges#ore-scanner-color)
  * [Cartridge Plant Analyzer](../wiki/Cartridges#cartridge-plant-analyzer)
  * [Tracker](../wiki/Cartridges#tracker)

------------------------------------------------------------------------------------------------------------------------------------

# Cartridges

Cartridges are used inside [tablets](../wiki/Tools#tablets) to do various tasks.

------------------------------------------------------------------------------------------------------------------------------------

## Cartridge (Access Controller)

* For configuring what [Access Card](../wiki/Access-Cards#access-cards) is needed to access a device.

| Catridge (Access Controller) | ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Cartridge.png)| | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Cartridge%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌ <!--✅17.11.2023✅-->
| Nameable    | ❌ <!--✅17.11.2023✅-->
| Prefab Hash | -1634532552
| Prefab Name | CartridgeAccessController
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 1 
| [Class](../wiki/Item-Classes#item-classes)           | Cartridge | 21 <!--✅17.11.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default   | 0  <!--✅17.11.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ | <!-- 300  -->

| Made In | [Security Printer T1](../wiki/Fabricators#structure-security-printer) 
| --- | --- | 
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureSecurityPrinter_BuildState4.png "Security Printer T1")](../wiki/Fabricators#structure-security-printer)
| Time | |
| Energy| 100| 
| [Iron `Fe`](../wiki/Reagents#iron-fe-)     | 1g|
| [Gold `Au`](../wiki/Reagents#gold-au-)     | 5g| |
| [Copper `Cu`](../wiki/Reagents#copper-cu-) | 5g| 

------------------------------------------------------------------------------------------------------------------------------------

## Atmos Analyzer

> The Lorenz atmos analyzer is a multi-functional mass-spectrometer designed by [ExMin](../wiki/Factions#exmin) for use with the OreCore [Handheld Tablet](../wiki/Tools#handheld-tablet). It displays the pressure, concentration and molar quantity of [gas](../wiki/Gasses) in rooms, tanks, or pipe networks.

* The atmos analyzer can be used to view atmospherics information of many items.
  * This is done by aiming at the device you wish to see the atmosphere of.
* [](.)<details><summary>Icon explanations:</summary>  
  ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Tablet%20UI/IconBoiling.png) Liquid is [boiling / evaporating]() <br><br>
  ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Tablet%20UI/IconCloud.png) Gas is [condensing]() <br><br>
  ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Tablet%20UI/IconSnowFlake.png) Gas / Liquid is [freezing]()
* [](.)<details><summary>Show UI:</summary>  
  * [](.)<details><summary>Room / World:</summary>  
    * When used in a room or outside, the analyzer shows:
      * Pressure
      * Temperature 
      * Amount of liquid
      * Size of the [cell]()
      * Composition   
    ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Tablet%20UI/AtmoA1.png)
  * [](.)<details><summary>Pipe Network:</summary>  
    * When used on a pipe network, the analyzer shows:
      * Pressure
      * Temperature 
      * Amount of liquid
      * Size of the [network]()
      * [Stress of the network]()
      * Energy [convected](../wiki/Physics#thermal-convection)
      * Energy [radiated](../wiki/Physics#thermal-radiation)
      * Energy from [latent heat]()   
      * Composition   
    ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Tablet%20UI/AtmoA2.png)
  * [](.)<details><summary>Item / Device:</summary>  
    * When used on an item or device, the analyzer shows:
      * Pressure
      * Temperature 
      * Amount of liquid
      * Size of the container
      * Energy [convected](../wiki/Physics#thermal-convection)
      * Energy [radiated](../wiki/Physics#thermal-radiation)
      * Energy from [latent heat]()   
      * Composition     
    ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Tablet%20UI/AtmoA3.png)
</details>

| Atmos Analyzer | ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Cartridge.png)| | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Cartridge%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌ <!--✅17.11.2023✅-->
| Nameable    | ❌ <!--✅17.11.2023✅-->
| Prefab Hash | -1550278665
| Prefab Name | CartridgeAtmosAnalyser
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 1 
| [Class](../wiki/Item-Classes#item-classes)           | Cartridge | 21 <!--✅17.11.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default   | 0  <!--✅17.11.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 120℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ | <!-- 300  -->

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time | |
| Energy| 100| 
| [Iron `Fe`](../wiki/Reagents#iron-fe-)     | 1g| 1g|
| [Gold `Au`](../wiki/Reagents#gold-au-)     | 5g| 5g|
| [Copper `Cu`](../wiki/Reagents#copper-cu-) | 5g| 5g|

------------------------------------------------------------------------------------------------------------------------------------

## Configuration
| Configuration| ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Cartridge.png)| | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Cartridge%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌ <!--✅17.11.2023✅-->
| Nameable    | ❌ <!--✅17.11.2023✅-->
| Prefab Hash | -932136011
| Prefab Name | CartridgeConfiguration
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 1 
| [Class](../wiki/Item-Classes#item-classes)           | Cartridge | 21 <!--✅17.11.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default   | 0  <!--✅17.11.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ | <!-- 300  -->

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time | |
| Energy| 100| 
| [Iron `Fe`](../wiki/Reagents#iron-fe-)     | 1g| 1g|
| [Gold `Au`](../wiki/Reagents#gold-au-)     | 5g| 5g|
| [Copper `Cu`](../wiki/Reagents#copper-cu-) | 5g| 5g|

------------------------------------------------------------------------------------------------------------------------------------

## ~~eReader~~
| ~~eReader~~| ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Cartridge.png)| |![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Cartridge%2070x70.png) 
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌ <!--✅17.11.2023✅-->
| Nameable    | ❌ <!--✅17.11.2023✅-->
| Prefab Hash | -1462180176
| Prefab Name | CartridgeElectronicReader
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 1 
| [Class](../wiki/Item-Classes#item-classes)           | Cartridge | 21 <!--✅17.11.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default   | 0  <!--✅17.11.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | 120℃ |
| [Autoignition](https://github.com/Niilo007/Stationeers-Research/wiki/Autoignition) Temperature | 300℃| <!-- 300  -->

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time | |
| Energy| 100| 
| [Iron `Fe`](../wiki/Reagents#iron-fe-)     | 1g| 1g|
| [Gold `Au`](../wiki/Reagents#gold-au-)     | 5g| 5g|
| [Copper `Cu`](../wiki/Reagents#copper-cu-) | 5g| 5g|

------------------------------------------------------------------------------------------------------------------------------------

## GPS

* The GPS cartridge shows the current world coordinates of the tablet.
  * The tablet displays rounded values, so it only shows the coordinates in 1 [meter](../wiki/Physics#units) resolution.
    * For more precise coordinate readings, see: [Hardsuit](../wiki/Suits#hardsuit), [Advanced Tablet](../wiki/Tools#advanced-tablet) and [Laptop](../wiki/Computers#laptop).
* [](.)<details><summary>Show UI:</summary>  
  ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Tablet%20UI/GPS1.png)
</details>

| GPS| ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Cartridge.png)| | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Cartridge%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌ <!--✅17.11.2023✅-->
| Nameable    | ❌ <!--✅17.11.2023✅-->
| Prefab Hash | -1957063345
| Prefab Name | CartridgeGPS
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 1 
| [Class](../wiki/Item-Classes#item-classes)           | Cartridge | 21 <!--✅17.11.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default   | 0  <!--✅17.11.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ | <!-- 300  -->

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time | |
| Energy| 100| 
| [Iron `Fe`](../wiki/Reagents#iron-fe-)     | 1g| 1g|
| [Gold `Au`](../wiki/Reagents#gold-au-)     | 5g| 5g|
| [Copper `Cu`](../wiki/Reagents#copper-cu-) | 5g| 5g|

------------------------------------------------------------------------------------------------------------------------------------

## ~~Medical Analyzer~~

> When added to the OreCore [Handheld Tablet](../wiki/Tools#handheld-tablet), [Asura's](../wiki/Factions#asura-biomedia) ReadyMed medical analyzer reveals the health, or otherwise, of users various organs. Due to a design flaw, older models were notorious for producing quasar-like levels of x-ray radiation. Recent advances in shielding have more than halved the risk to users.

| ~~Medical Analyzer~~| ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Cartridge.png)| | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Cartridge%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌ <!--✅17.11.2023✅-->
| Nameable    | ❌ <!--✅17.11.2023✅-->
| Prefab Hash | -1116110181
| Prefab Name | CartridgeMedicalAnalyser
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 1 
| [Class](../wiki/Item-Classes#item-classes)           | Cartridge | 21 <!--✅17.11.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default   | 0  <!--✅17.11.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 120℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ | <!-- 300  -->

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time | |
| Energy| 100| 
| [Iron `Fe`](../wiki/Reagents#iron-fe-)     | 1g| 1g|
| [Gold `Au`](../wiki/Reagents#gold-au-)     | 5g| 5g|
| [Copper `Cu`](../wiki/Reagents#copper-cu-) | 5g| 5g|

------------------------------------------------------------------------------------------------------------------------------------

## Network Analyzer

> A minor masterpiece of micro-electronic engineering, the network analyzer displays the current, voltage and wattage of a cable network, as well as any devices connected to it. Based on a widely-copied [Sinotai](../wiki/Factions#sinotai) design, it's used in conjunction with the OreCore [Handheld Tablet](../wiki/Tools#handheld-tablet).

| Network  Analyzer |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Cartridge.png)| | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Cartridge%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌ <!--✅17.11.2023✅-->
| Nameable    | ❌ <!--✅17.11.2023✅-->
| Prefab Hash | 1606989119
| Prefab Name | CartridgeNetworkAnalyser
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 1 
| [Class](../wiki/Item-Classes#item-classes)           | Cartridge | 21 <!--✅17.11.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default   | 0  <!--✅17.11.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 120℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ | <!-- 300  -->

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time | |
| Energy| 100| 
| [Iron `Fe`](../wiki/Reagents#iron-fe-)     | 1g| 1g|
| [Gold `Au`](../wiki/Reagents#gold-au-)     | 5g| 5g|
| [Copper `Cu`](../wiki/Reagents#copper-cu-) | 5g| 5g|

------------------------------------------------------------------------------------------------------------------------------------

## Ore Scanner

> When inserted into a [Handheld Tablet](../wiki/Tools#handheld-tablet) and used in conjunction with a [Ground Penetrating Radar (GPR)](../wiki/Tools#ground-penetrating-radar-gpr), the scanner will display minerals hidden underground on the tablet.

| Ore Scanner| ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Cartridge.png)| | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Cartridge%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌ <!--✅17.11.2023✅-->
| Nameable    | ❌ <!--✅17.11.2023✅-->
| Prefab Hash | -1768732546
| Prefab Name | CartridgeOreScanner
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 1 
| [Class](../wiki/Item-Classes#item-classes)           | Cartridge | 21 <!--✅17.11.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default   | 0  <!--✅17.11.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ | <!-- 300  -->

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time | |
| Energy| 100| 
| [Iron `Fe`](../wiki/Reagents#iron-fe-)     | 1g| 1g|
| [Gold `Au`](../wiki/Reagents#gold-au-)     | 5g| 5g|
| [Copper `Cu`](../wiki/Reagents#copper-cu-) | 5g| 5g|

------------------------------------------------------------------------------------------------------------------------------------

## Ore Scanner (Color)

> When inserted into a [Handheld Tablet](../wiki/Tools#handheld-tablet) and used in conjunction with a [Ground Penetrating Radar (GPR)](../wiki/Tools#ground-penetrating-radar-gpr), the scanner will display minerals hidden underground in different colors on the tablet.  
>   
> Iron and Nickle = red   
> Ice, Lead, Cobalt = cyan   
> Gold and Silver = green   
> Coal and Silicon = magenta   
> Copper and Oxite = yellow   
> Volatiles and Uranium = white    

| Ore Scanner (Color)| ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Cartridge.png)| | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Cartridge%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌ <!--✅17.11.2023✅-->
| Nameable    | ❌ <!--✅17.11.2023✅-->
| Prefab Hash | 1738236580
| Prefab Name | CartridgeOreScannerColor
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 1 
| [Class](../wiki/Item-Classes#item-classes)           | Cartridge | 21 <!--✅17.11.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default   | 0  <!--✅17.11.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ | <!-- 300  -->

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time | |
| Energy| 100| 
| [Iron `Fe`](../wiki/Reagents#iron-fe-)     | 1g| 1g|
| [Gold `Au`](../wiki/Reagents#gold-au-)     | 5g| 5g|
| [Copper `Cu`](../wiki/Reagents#copper-cu-) | 5g| 5g|
| [Electrum](../wiki/Reagents#Electrum)| 10g| 10g|
| [Invar](../wiki/Reagents#Invar)| 10g| 10g|
| [Constantan](../wiki/Reagents#Constantan)| 5g| 5g|
| [Solder](../wiki/Reagents#Solder)| 5g| 5g|
| [Silicon `Si`](../wiki/Reagents#Silicon-si-)| 5g| 5g|

------------------------------------------------------------------------------------------------------------------------------------

## Cartridge Plant Analyzer
| Cartridge Plant Analyzer| ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Cartridge.png)| | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Cartridge%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌ <!--✅17.11.2023✅-->
| Nameable    | ❌ <!--✅17.11.2023✅-->
| Prefab Hash | 1101328282
| Prefab Name | CartridgePlantAnalyser
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 1 
| [Class](../wiki/Item-Classes#item-classes)           | Cartridge | 21 <!--✅17.11.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default   | 0  <!--✅17.11.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | NA |
| [Autoignition](../wiki/Autoignition) Temperature | NA | <!-- 300  -->

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time | |
| Energy| 100| 
| [Iron `Fe`](../wiki/Reagents#iron-fe-)     | 1g| 1g|
| [Gold `Au`](../wiki/Reagents#gold-au-)     | 5g| 5g|
| [Copper `Cu`](../wiki/Reagents#copper-cu-) | 5g| 5g|

------------------------------------------------------------------------------------------------------------------------------------

## Tracker

* The tracker cartridge tracks players and beacons.
  * The tracker shows the name of the target, a direction and a distance.    
    * Use the scroll wheel to change the target you want to track.
* [](.)<details><summary>Show UI:</summary>  
  ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Tablet%20UI/Tracker1.png)
</details>

| Tracker| ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Cartridge.png)| | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Cartridge%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌ <!--✅17.11.2023✅-->
| Nameable    | ❌ <!--✅17.11.2023✅-->
| Prefab Hash | 81488783
| Prefab Name | CartridgeTracker
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 1 
| [Class](../wiki/Item-Classes#item-classes)           | Cartridge | 21 <!--✅17.11.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default   | 0  <!--✅17.11.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 120℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ | <!-- 300  -->

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time | |
| Energy| 100| 
| [Iron `Fe`](../wiki/Reagents#iron-fe-)     | 1g| 1g|
| [Gold `Au`](../wiki/Reagents#gold-au-)     | 5g| 5g|
| [Copper `Cu`](../wiki/Reagents#copper-cu-) | 5g| 5g|

------------------------------------------------------------------------------------------------------------------------------------
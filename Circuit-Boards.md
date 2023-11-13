* [Home](../wiki)
* [Consoles](../wiki/consoles#kit-consoles)
* [Display Cards](../wiki/Circuit-Boards#Display-Cards)
  * [Advanced Airlock](../wiki/Circuit-Boards#Advanced-Airlock)
  * [Solar Control](../wiki/Circuit-Boards#Solar-Control)

------------------------------------------------------------------------------------------------------------------------------------------------------

# Display Cards

------------------------------------------------------------------------------------------------------------------------------------------------------

## Advanced Airlock

* Devices:
  * Door (Interior)
  * Door (Exterior)
  * Vent (Interior)
  * Vent (Exterior)
  * Gas Sensor
  * Light, (Optional)
    * Multiple can be selected.
    * Lights turn on when the airlock is cycling. And off when done.
* Internal and external pressure can be changed in the config.
  * Setting both to 0kPa allows for faster cycling.

| Advanced Airlock | ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Consoles/CircuitBoard.png)| |![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Circuit%20Board%2070x70.png) 
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌ 
| Nameable    | ❌ 
| Prefab Hash | 1633663176
| Prefab Name | CircuitboardAdvAirlockControl
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 1 
| [Class](../wiki/Item-Classes#item-classes)           | [Circuit Board](#Circuit-Boards) | 7
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default                          | 0
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ | <!-- 300℃ -->

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time                                       |
| Energy                                     | 100 | 
| [Iron `Fe`](../wiki/Reagents#Iron-fe-)     | 1g  | 1g 
| [Gold `Au`](../wiki/Reagents#Gold-au-)     | 5g  | 5g 
| [Copper `Cu`](../wiki/Reagents#Copper-cu-) | 5g  | 5g 

------------------------------------------------------------------------------------------------------------------------------------------------------

## Solar Control

------------------------------------------------------------------------------------------------------------------------------------------------------

## Power Control

* Controls the `On` variable of the selected device.

------------------------------------------------------------------------------------------------------------------------------------------------------

## Mode Control

------------------------------------------------------------------------------------------------------------------------------------------------------

## Door Control

* Controls the `Open` variable of the selected device.
  * Can control multiple doors.
* Some devices can be selected to be used as inputs:
  * [Trigger Plates](../wiki/Sensors#structure-trigger-plate-small).
  * [Motion Sensor](../wiki/Sensors#structure-motion-sensor)
* Setting "Manual Operation" to "Disabled" locks the doors.
  * Setting "Manual Operation" to "Enabled" allows the doors to be opened like normal.
* Has two modes:
  * Toggle:
    * Activation toggles the state of the doors.
      * If a door is open, it closes. and vice versa.
  * Linked:
    * ~~All doors mirror the state of the console.~~

------------------------------------------------------------------------------------------------------------------------------------------------------

## Graph Display

* Reads the `Setting` variable of the selected device.
  * Selecting multiple devices, shows the average value of all selected devices.
* Shows 30s of data.
* Updates every tick (every 0.5s).
* The color of the graph depends on the color of the console.

------------------------------------------------------------------------------------------------------------------------------------------------------
* [Home](../wiki)
* [Logic Devices](../wiki/Logic-Devices)
* [Switches](../wiki/Switches#Switches)
  * [Kit (Logic Switch)](../wiki/Switches#kit-Logic-Switch)
    * [Structure (Switch)](../wiki/Switches#structure-Switch)
    * [Structure (Lever)](../wiki/Switches#structure-Lever)
    * [Structure (Button)](../wiki/Switches#structure-Button)
    * [Structure (Dial)](../wiki/Switches#structure-Dial)
    * [Structure (Important Button)](../wiki/Switches#structure-Important-Button)

------------------------------------------------------------------------------------------------------------------------------------

# Switches

------------------------------------------------------------------------------------------------------------------------------------

## Kit (Logic Switch)

| Kit (Logic Switch) |||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Logic/ItemKitLogicSwitch.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ |
| Prefab Hash | 124499454
| Prefab Name | ItemKitLogicSwitch
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 10
| [Class](../wiki/Item-Classes#item-classes)           | None |0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits| 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer) |
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)|
| Time                                       |      | 
| Energy                                     | 1000 |  
| [Gold `Au`](../wiki/Reagents#gold-au-)     | 1g   | 1g | 
| [Copper `Cu`](../wiki/Reagents#copper-cu-) | 1g   | 1g | 

------------------------------------------------------------------------------------------------------------------------------------

### Structure (Switch)

| Switch |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Logic/StructureLogicSwitch2.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ |
| Prefab Hash | 321604921
| Prefab Name | StructureLogicSwitch2
|____________ **Durability** ____________| ______________| ______________ 
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Logic Switch)](#kit-Logic-Switch) | 1
|.............................................................| .........................| .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)

| Placement        |            | | Dimensions |     |
|------------------|------------|-|------------|-----|
| Snapping         | Small Grid | | Length     | 1
| Rotation         | Any        | | Height     | 1
| Required Support | Wall       | | Width      | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type   | Min        | Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |
| [Open](../wiki/Logic-Types#Open)                                 | bool   | 0          | 1          | ✔    | ✔    | State of the switch.
| [Lock](../wiki/Logic-Types#Lock)                                 | bool   | 0          | 1          | ✔    | ❌   |
| [Setting](../wiki/Logic-Types#Setting)                           | bool   | 0          | 1          | ✔    | ❌   | Mirrors the state of [Open](../wiki/Logic-Types#Open).
| [PrefabHash](../wiki/Logic-Types#PrefabHash)                     | int    | 321604921  | 321604921  | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                   | int    |            |            | ✔    | ❌   |

| Connections             | Port     | Description           |
|-------------------------|----------|-----------------------|
| Data                    | 0
| Data                    | 1

------------------------------------------------------------------------------------------------------------------------------------

### Structure (Lever)

| Lever |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Logic/StructureLogicSwitch.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ |
| Prefab Hash | 1220484876
| Prefab Name | StructureLogicSwitch
|____________ **Durability** ____________| ______________| ______________ 
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Logic Switch)](#kit-Logic-Switch) | 1
|.............................................................| .........................| .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)

| Placement        |            | | Dimensions |     |
|------------------|------------|-|------------|-----|
| Snapping         | Small Grid | | Length     | 1
| Rotation         | Any        | | Height     | 1
| Required Support | Wall       | | Width      | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type   | Min        | Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |
| [Open](../wiki/Logic-Types#Open)                                 | bool   | 0          | 1          | ✔    | ✔    | State of the switch.
| [Lock](../wiki/Logic-Types#Lock)                                 | bool   | 0          | 1          | ✔    | ❌   |
| [Setting](../wiki/Logic-Types#Setting)                           | bool   | 0          | 1          | ✔    | ❌   | Mirrors the state of [Open](../wiki/Logic-Types#Open).
| [PrefabHash](../wiki/Logic-Types#PrefabHash)                     | int    | 1220484876 | 1220484876 | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                   | int    |            |            | ✔    | ❌   |

| Connections             | Port     | Description           |
|-------------------------|----------|-----------------------|
| Data                    | 0
| Data                    | 1

------------------------------------------------------------------------------------------------------------------------------------

### Structure (Button)

* Emits a 1 tick pulse when pressed.

| Button |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Logic/StructureLogicButton.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ |
| Prefab Hash | 491845673
| Prefab Name | StructureLogicButton
|____________ **Durability** ____________| ______________| ______________ 
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Logic Switch)](#kit-Logic-Switch) | 1
|.............................................................| .........................| .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)

| Placement        |            | | Dimensions |     |
|------------------|------------|-|------------|-----|
| Snapping         | Small Grid | | Length     | 1
| Rotation         | Any        | | Height     | 1
| Required Support | Wall       | | Width      | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type   | Min        | Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |
| [Activate](../wiki/Logic-Types#Activate)                         | bool   | 0          | 1          | ✔    | ❌   | Pulse output.
| [Setting](../wiki/Logic-Types#Setting)                           | bool   | 0          | 1          | ✔    | ❌   | Mirrors the state of [Open](../wiki/Logic-Types#Open).
| [PrefabHash](../wiki/Logic-Types#PrefabHash)                     | int    | 491845673  | 491845673  | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                   | int    |            |            | ✔    | ❌   |

| Connections             | Port     | Description           |
|-------------------------|----------|-----------------------|
| Data                    | 0
| Data                    | 1

------------------------------------------------------------------------------------------------------------------------------------

### Structure (Dial)

> An assignable dial with up to 1000 modes.

* The `Mode` (max setting) can be set by using a [screwdriver](../wiki/Tools#Screw-Drivers) on the screws, on the front face of the dial.

| Dial |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Logic/StructureLogicDial.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ |
| Prefab Hash | 554524804
| Prefab Name | StructureLogicDial
|____________ **Durability** ____________| ______________| ______________ 
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Logic Switch)](#kit-Logic-Switch) | 1
|.............................................................| .........................| .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)

| Placement        |            | | Dimensions |     |
|------------------|------------|-|------------|-----|
| Snapping         | Small Grid | | Length     | 1
| Rotation         | Any        | | Height     | 1
| Required Support | Wall       | | Width      | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type   | Min        | Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |
| [Mode](../wiki/Logic-Types#Mode)                                 | int    | 0          | 1000       | ✔    | ✔    |
| [Setting](../wiki/Logic-Types#Setting)                           | int    | 0          | 1000       | ✔    | ✔    | 
| [Ratio](../wiki/Logic-Types#Ratio)                               | float  | 0          | 1          | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)                     | int    | 554524804  | 554524804  | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                   | int    |            |            | ✔    | ❌   |

| [Mode](../wiki/Logic-Types#Mode)| Name     | Description |
| ---- | -------- |-------------|
| 0    | 0        | Max [Setting](../wiki/Logic-Types#Setting) = 0.
| 1    | 1        | Max [Setting](../wiki/Logic-Types#Setting) = 1.
| ...  | ...      |
| 999  | 999      | Max [Setting](../wiki/Logic-Types#Setting) = 999.
| 1000 | 1000     | Max [Setting](../wiki/Logic-Types#Setting) = 1000.

| Connections             | Port     | Description           |
|-------------------------|----------|-----------------------|
| Data                    | 0

------------------------------------------------------------------------------------------------------------------------------------

### Structure (Important Button)

* Emits a 1 tick pulse when pressed.
* Setting [Lock](../wiki/Logic-Types#Lock) to "1" prevents the button from being pressed, and locks the state of the lid.
* The button works without power, Providing power causes sound and light to be emitted from the button.

| Important Button |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Logic/StructureEmergencyButton.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ |
| Prefab Hash | 1668452680
| Prefab Name | StructureEmergencyButton
|____________ **Durability** ____________| ______________| ______________ 
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Logic Switch)](#kit-Logic-Switch) | 1
|.............................................................| .........................| .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)

| Placement        |            | | Dimensions |     |
|------------------|------------|-|------------|-----|
| Snapping         | Small Grid | | Length     | 1
| Rotation         | Any        | | Height     | 2
| Required Support | None       | | Width      | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type   | Min        | Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |
| [Power](../wiki/Logic-Types#Power)                               | bool   | 0          | 1          | ✔    | ❌   | 
| [Open](../wiki/Logic-Types#Open)                                 | bool   | 0          | 1          | ✔    | ✔    | Cover plate state.
| [Error](../wiki/Logic-Types#Error)                               | bool   | 0          | 1          | ✔    | ❌   |
| [Activate](../wiki/Logic-Types#Activate)                         | bool   | 0          | 1          | ✔    | ❌   | Pulse output.
| [Lock](../wiki/Logic-Types#Lock)                                 | bool   | 0          | 1          | ✔    | ✔    |
| [Setting](../wiki/Logic-Types#Setting)                           | bool   | 0          | 1          | ✔    | ❌   | Mirrors the state of [Activate](../wiki/Logic-Types#Activate).
| [On](../wiki/Logic-Types#On)                                     | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)               | float  | -1         | 50         | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)                     | int    | 1668452680 | 1668452680 | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                   | int    |            |            | ✔    | ❌   |

| Connections             | Port     | Description           |
|-------------------------|----------|-----------------------|
| Data                    | 0
| Power                   | 1

------------------------------------------------------------------------------------------------------------------------------------
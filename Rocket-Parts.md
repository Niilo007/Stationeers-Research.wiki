* [Home](../wiki)

---

# Structure (Liquid Rocket Engine Basic)
|__ Liquid Rocket Engine Basic __ | _________________ |____________|
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/LiquidRocketEngineBasic.png)| ||
|____________ **General** ____________| ____________ | ____________
| Paintable | ✔ |
|Prefab Hash| -1748149715
|Prefab Name| LiquidRocketEngineBasic
|____________ **Durability** ____________| ____________ | ____________
| Shatter Temperature |  | || 
| Flashpoint Temperature |  |
| [Autoignition](https://github.com/Niilo007/Stationeers-Research/wiki/Autoignition) Temperature |  |
|____________ **Internal** ____________| ____________ |____________
| Volume | 20 l |
| Max Pressure |  |
| Convection | 
| Radiation | 
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use | 200W | 200W 
| Heat Generation | | 
|________ **Rocket Engine** ________| ____ **Min** ____ | ____ **Max** ____
| Thrust | ~6kN| ~30kN
| Specific Impulse | | 230s 

| Device Logic Variables | Type | Min | Max | Read | Write |
| --- | --- | --- | --- | --- | --- |
| Power | bool |0 | | ✔ | ❌ |
| Error | bool | 0 | 1 | ✔ | ❌ |
| Pressure| float | 0 |  | ✔ | ❌ |
| Temperature| float | 0 |  | ✔ | ❌ |
| Setting | int | 0 | 100 | ✔ | ✔ |
| RatioOxygen | float | 0 | 1 | ✔ | ❌ |
| RatioCarbonDioxide | float | 0 | 1 | ✔ | ❌ |
| RatioNitrogen| float | 0 | 1 | ✔ | ❌ |
| RatioPollutant| float | 0 | 1 | ✔ | ❌ |
| RatioVolatiles| float | 0 | 1 | ✔ | ❌ |
| RatioWater| float | 0 | 1 | ✔ | ❌ |
| Maximum | int | 100| 100| ✔ | ❌ |
| Ratio | float | 0 | 1 | ✔ | ❌ |
| On | bool | 0 | 1 | ✔ | ✔ |
| RequiredPower | int | -1 | 200 | ✔ | ❌ |
| TotalMoles | float | 0 |  | ✔ | ❌ |
| RatioNitrousOxide| float | 0 | 1 | ✔ | ❌ |
| PrefabHash | int| -1748149715| -1748149715| ✔ | ❌ | 
| Combustion | bool | 0 | 1 | ✔ | ❌ |

---

# Structure (Battery)
|________ Structure Battery Small ________ | _________________ |____________|
| --- | --- | --- |
| ![]()| ||
|____________ **General** ____________| ____________ | ____________
| Paintable | ✔ |
|Prefab Hash| -2123455080
|Prefab Name| 
|____________ **Durability** ____________| ____________ | ____________
| Shatter Temperature |  | || 
| Flashpoint Temperature |  |
| [Autoignition](https://github.com/Niilo007/Stationeers-Research/wiki/Autoignition) Temperature |  |
|____________ **Battery** ____________ | ____________ | ____________
|Charge| 900,000J

| Device Logic Variables | Type | Min | Max | Read | Write |
| --- | --- | --- | --- | --- | --- | 
| Charge | float | 0 | 900,000 | ✔ | ❌ |
| Maximum | int | 900,000| 900,000| ✔ | ❌ |
| Ratio | float | 0 | 1 | ✔ | ❌ |
| PowerPotential | float | 0 | | ✔ | ❌ |
| PowerActual | float |0 | | ✔ | ❌ |
| On | bool | 0 | 1 | ✔ | ✔ |
| PrefabHash | int| -2123455080| -2123455080| ✔ | ❌ |

---

# Structure (Tank1)
|________ Structure Spherical Tank ________ | _________________ |____________|
| --- | --- | --- |
| ![]()| ||
|____________ **General** ____________| ____________ | ____________
| Paintable | ✔ |
|Prefab Hash| -947062903
|Prefab Name| 
|____________ **Durability** ____________| ____________ | ____________
| Shatter Temperature |  | || 
| Flashpoint Temperature |  |
| [Autoignition](https://github.com/Niilo007/Stationeers-Research/wiki/Autoignition) Temperature |  |
|____________ **Internal** ____________| ____________ |____________
| Volume | 125 l |
| Max Pressure |  |
| Convection | 
| Radiation | 

| Device Logic Variables | Type | Min | Max | Read | Write |
| --- | --- | --- | --- | --- | --- | 
| Pressure| float | 0 |  | ✔ | ❌ |
| Temperature| float | 0 |  | ✔ | ❌ |
| Setting | int | 0 | 100 | ✔ | ✔ |
| RatioOxygen | float | 0 | 1 | ✔ | ❌ |
| RatioCarbonDioxide | float | 0 | 1 | ✔ | ❌ |
| RatioNitrogen| float | 0 | 1 | ✔ | ❌ |
| RatioPollutant| float | 0 | 1 | ✔ | ❌ |
| RatioVolatiles| float | 0 | 1 | ✔ | ❌ |
| RatioWater| float | 0 | 1 | ✔ | ❌ |
| Maximum | int | 100| 100| ✔ | ❌ |
| Ratio | float | 0 | 1 | ✔ | ❌ |
| Quantity| | 0 |  | ✔ | ❌ |
| TotalMoles | float | 0 |  | ✔ | ❌ |
| RatioNitrousOxide| float | 0 | 1 | ✔ | ❌ |
| PrefabHash | int| -947062903| -947062903| ✔ | ❌ |
| Combustion | bool | 0 | 1 | ✔ | ❌ |

---

# Structure (Tank2)
|________ Structure Capsule Tank ________ | _________________ |____________|
| --- | --- | --- |
| ![]()| ||
|____________ **General** ____________| ____________ | ____________
| Paintable | ✔ |
|Prefab Hash| 1063087964
|Prefab Name| 
|____________ **Durability** ____________| ____________ | ____________
| Shatter Temperature |  | || 
| Flashpoint Temperature |  |
| [Autoignition](https://github.com/Niilo007/Stationeers-Research/wiki/Autoignition) Temperature |  |
|____________ **Internal** ____________| ____________ |____________
| Volume | 250 l |
| Max Pressure |  |
| Convection | 
| Radiation | 

| Device Logic Variables | Type | Min | Max | Read | Write |
| --- | --- | --- | --- | --- | --- | 
| Pressure| float | 0 |  | ✔ | ❌ |
| Temperature| float | 0 |  | ✔ | ❌ |
| Setting | int | 0 | 100 | ✔ | ✔ |
| RatioOxygen | float | 0 | 1 | ✔ | ❌ |
| RatioCarbonDioxide | float | 0 | 1 | ✔ | ❌ |
| RatioNitrogen| float | 0 | 1 | ✔ | ❌ |
| RatioPollutant| float | 0 | 1 | ✔ | ❌ |
| RatioVolatiles| float | 0 | 1 | ✔ | ❌ |
| RatioWater| float | 0 | 1 | ✔ | ❌ |
| Maximum | int | 100| 100| ✔ | ❌ |
| Ratio | float | 0 | 1 | ✔ | ❌ |
| Quantity| | 0 |  | ✔ | ❌ |
| TotalMoles | float | 0 |  | ✔ | ❌ |
| RatioNitrousOxide| float | 0 | 1 | ✔ | ❌ |
| PrefabHash | int| 1063087964| 1063087964| ✔ | ❌ |
| Combustion | bool | 0 | 1 | ✔ | ❌ |

---
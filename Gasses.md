* [Home](../wiki)
* [Reagents](../wiki/Reagents)
  * [Elements](../wiki/Reagents#elements)
* Gasses
  * [Properties](../wiki/Gasses#properties)
  * [Phase Changes](../wiki/Gasses#phase-changes)
  * [Liquid Pressure](../wiki/Gasses#liquid-pressure)

------------------------------------------------------------------------------------------------------------------------------

<!--
LOWER_FLAMMABLE_LIMIT_VOLATILES = 0.04f;
UPPER_FLAMMABLE_LIMIT_VOLATILES = 0.95f;
LIMITING_OXYGEN_CONCENTRATION = 0.05f;
-->

# Properties
|| ![N₂](https://stationeers-wiki.com/images/7/78/Icon-nitrogen.png)| ![O₂](https://stationeers-wiki.com/images/c/c2/Icon-oxygen.png)| ![CO₂](https://stationeers-wiki.com/images/6/6b/Icon-carbondioxide.png)| ![X](https://stationeers-wiki.com/images/2/2b/Icon-pollutant.png)| ![N₂O](https://stationeers-wiki.com/images/d/d9/Icon-nitrousoxide.png)| ![H₂O](https://stationeers-wiki.com/images/5/5d/Icon-water.png)| ![Vol](https://stationeers-wiki.com/images/5/59/Icon-volatiles.png)|
| ---------------------------- | ----------- | ----------- | ----------- | ----------- | ----------- | --------- | ---------- |
| Boiling Point 100 kPa (K)| 75 (-198.15℃)| 90 (-183,15℃)|             |             |         |373.15 (100℃)|111.51 (-161.64℃)|
| Freezing Temperature (K)| 40.01 (-233.14℃)| 56.416 (-216.734℃)| 217.82 (-55.33℃)| 173.32 (-99.83℃)| 252.1 (-21.05)|273.15 (0℃)|81.6 (-191,55℃)|
| Critical Pressure (kPa)      | 6000        | 6000        | 6000        | 6000        | 2000        |6000       |6000        |
| Critical Temperature (K)     | 190 (-83.15℃)| 162.2 (-110.95℃)| 265 (-8.15℃)| 425 (151.85℃)| 430.6 (157.45℃)|643 (369.85℃)|195 (-78.15℃)|
| Latent Heat (J/mol)          | 500         | 800         | 600         | 2000        | 4000        |8000       |1000        |
| Molar Mass (g)               | 28.02       | 15.99       | 44.01       | 64          | 46          |18.01      |16.04       |
| Molar Volume Liquid (l/mol)  | 0.0348      | 0.03        | 0.04        | 0.04        | 0.026       |0.018      |0.04        |
| Specific Heat (J/K/mol)      | 20.6        | 21.1        | 28.2        | 24.8        | 37.2        |72         |20.4        |
| Triple Point Pressure (kPa)  | 6.3         | 6.3         | 517         | 1800        | 800         |6.3        |6.3         |
| Triple Point Temperature (K)| 40.01 (-233.14℃)| 56.416 (-216.734℃)| 217.82 (-55.33℃)| 173.32 (-99.83℃)| 252.1 (-21.05)|273.15 (0℃)|81.6 (-191,55℃)|
| Enthalpy (J/mol)             |             |             |             |             |             |           |286000      |

---

# Phase Changes

![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/PhaseChangeUpdatedLinear.PNG)
![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/PhaseChangeUpdatedLog.PNG)

----

![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/PhaseChangeUpdatedLinearC.PNG)
![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/PhaseChangeUpdatedLogC.PNG)

<!--![Phase Changes](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/Phase%20Change%20Graph%201.PNG)-->
<!--![Phase Changes](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/Phase%20Change%20Graph%202.PNG)-->

---

# Liquid Pressure
$P = \frac{LVR \times R \times T}{m} + \frac{5}{1 - LVR} $    
Pressure(Pa) = Liquid_Volume_Ratio * Ideal_Gas_Constant * Temperature(K) / Mass_Of_Liquid(g) + (5 / (1 - Liquid_Volume_Ratio)  
$LVR = \frac{V_L}{V_C}$    
Liquid_Volume_Ratio = Volume_Of_Liquid(m³) / Volume_Of_Container(m³)  
$m = n \times M$   
Mass_Of_Liquid(g) = Amount_Of_Liquid(mol) * Molar_Mass(g/mol)  
$n = \frac{V_L}{V_M}$    
Amount_Of_Liquid(mol) = Volume_Of_Liquid(m³) / Molar_Volume_Of_Liquid(m³/mol)    
$R = 8.3144$   
Ideal_Gas_Constant = 8.3144    
![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/Liquid%20Pressure.PNG)  


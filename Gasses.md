* [Home](../wiki)
* [Elements](../wiki/Elements)
* Gasses
  * [Properties](#properties)
  * [Phase Changes](#phase-changes)
  * [Liquid Pressure](#liquid-pressure)
---

# Properties
|| ![N₂](https://stationeers-wiki.com/images/7/78/Icon-nitrogen.png)| ![O₂](https://stationeers-wiki.com/images/c/c2/Icon-oxygen.png)| ![CO₂](https://stationeers-wiki.com/images/6/6b/Icon-carbondioxide.png)| ![X](https://stationeers-wiki.com/images/2/2b/Icon-pollutant.png)| ![N₂O](https://stationeers-wiki.com/images/d/d9/Icon-nitrousoxide.png)| ![H₂O](https://stationeers-wiki.com/images/5/5d/Icon-water.png)| ![Vol](https://stationeers-wiki.com/images/5/59/Icon-volatiles.png)|
| ---------------------------- | ----------- | ----------- | ----------- | ----------- | ----------- | --------- | ---------- |
| Boiling Point 100 kPa (K)    | ~75         | 90.18       | 216.6       | 270.15      | 294         |373.15     |111.51      |
| Freezing Temperature (K)     | ~40         | 90.18       | 216.6       | 270.15      | 294         |373.15     |111.51      |
| Critical Pressure (kPa)      | ~6000       | 5005        | 7295.4      | 7880        | 1013        |22100      |4599        |
| Critical Temperature (K)     | ~190        | 154.55      | 270.15      | 430.5       | 431         |647.15     |190.56      |
| Latent Heat (J/mol)          | ~500        | 3410        | 15326       | 25700       | 33100       |40650      |8190        |
| Molar Mass (g)               | 28.02       | 15.99       | 44.01       | 64          | 46          |18.01      |16.04       |
| Molar Volume Liquid (l/mol)  | 0.0348      | 0.03        | 0.04        | 0.04        | 0.026       |0.018      |0.04        |
| Specific Heat (J/K/mol)      | 20.6        | 21.1        | 28.2        | 24.8        | 37.2        |72         |20.4        |
| Triple Point Pressure (kPa)  | 6.3         | 0.15        | 517.8       | 0.17        | 88          |0.61       |11.7        |
| Triple Point Temperature (K) | ~40         | 54.75       | 216.6       | 197.5       | 262         |273.16     |90.68       |
| Enthalpy (J/mol)             |             |             |             |             |             |           |286000      |

---

# Phase Changes
![Phase Changes](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/Phase%20Change%20Graph%201.PNG)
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


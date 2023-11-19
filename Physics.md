* [Home](../wiki)
* [Autoignition](../wiki/Autoignition#Autoignition)
* [Gasses](../wiki/Gasses#properties)
* [Chemistry](../wiki/Chemistry#Chemistry)
* [Physics](../wiki/Physics#Physics)

------------------------------------------------------------------------------------------------------------------------------------------------

# Physics

## Units

| Symbol  | Unit        | Unit Symbol | Quantity                       | Definition  |
|---------|-------------|-------------|--------------------------------|-------------|
| n       | Mole        | mol         | Chemical Amount                |
| T       | Kelvin      | K           | Thermodynamic Temperature      |
|         | Celsius     | ℃          | Temperature                    |
| t       | Second      | s           | Time                           | 
|         | Tick        |             | Physics Steps                  | 0.5s
| V       | Cubic Metre | m           | Spatial Volume                 | m³
|         | Liter       | l           | Spatial Volume                 |
| P*      | Watt        | W           | Power                          | J/Tick
| E       | Joule       | J           | Energy                         |
| P*      | Pascal      | Pa          | Pressure                       |
|         | kiloPascal  | kPa         | Pressure                       | Pa/1000

## Constants

| Symbol  | Value       | Name                       |
|---------|-------------|----------------------------|
| R       | 8.3144      | Ideal Gas Constant

------------------------------------------------------------------------------------------------------------------------------------------------

## Thermodynamics

------------------------------------------------------------------------------------------------------------------------------------------------

### Ideal Gas Law

* Amount(mol) = (Pressure(Pa) * Volume(m³)) / (Ideal Gas Constant * Temperature(K))    
  * Ideal Gas Constant = 8.3144

$n = (P \times V) \div (R \times T) $    
 
$n = \frac{P \times V}{R \times T}$   

------------------------------------------------------------------------------------------------------------------------------------------------

### Thermal Convection

* Thermal convection happens fastest above 101.325 kPa, but works at any pressure above 0.
* Thermal convection power is linear with temperature Δ.
* [](.)<details><summary>Show example graph:</summary>    
  * Graph shows effects of temperature Δ and pressure on two different objects.
  ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/ThermalConvection1.PNG)
</details>

[](.)<details><summary>Convection power can be calculated with the following formula:</summary>
  E = `thermalconvection * 50 * RATIOONEATMOSPHERECLAMPED(pressure1) * RATIOONEATMOSPHERECLAMPED(pressure2) * (temperature1 - temperature2)`
</details>

$E = ThermalConvection \times 50 \times \min\bigl(\frac{P_1}{101.325},1\bigl) \times \min\bigl(\frac{P_2}{101.325},1\bigl) \times \Bigl(T_1 - T_2\Bigl)$

* "Thermal Convection" is listed in the stationpedia and wiki page of items.
* [](.)<details><summary>More details:</summary>
E = `CALCULATETHINGCONVECTION(convectionfactor, surfacearea, temperature1, temperature2, pressure1, pressure2)`<br><br>
    `CALCULATETHINGCONVECTION` = `GETCONVECTIONHEAT(surfacearea * RATIOONEATMOSPHERECLAMPED(pressure1) * RATIOONEATMOSPHERECLAMPED(pressure2), 
(temperature1),(temperature2)) * 0.5 * 1 * convectionfactor`<br><br>
$E = \Biggl( 100 \times A \times \min\bigl(\frac{P_1}{101.325},1\bigl) \times \min\bigl(\frac{P_2}{101.325},1\bigl) \times \Bigl(T_1 - T_2\Bigl) \Biggl) \times 0.5 \times convectionfactor$<br><br>
  * "convectionfactor" is not the same value as "Thermal Convection".
    * convectionfactor * surfacearea  = "Thermal Convection".
    * "Thermal Convection" is listed in the stationpedia and wiki page of items.
</details>

------------------------------------------------------------------------------------------------------------------------------------------------

[](.)<details><summary>**GETCONVECTIONHEAT**</summary>
`GETCONVECTIONHEAT` = `100 * surfacearea * (temperature1 - temperature2)`
</details>

$100 \times A \times (T_1 - T_2)$

* The value of surface area is not easily available.

------------------------------------------------------------------------------------------------------------------------------------------------
[](.)<details><summary>**RATIOONEATMOSPHERECLAMPED**</summary>
`RATIOONEATMOSPHERECLAMPED` = `max(min(pressure / 101.325, 1), 0)`
</details>

$max\Bigl(min(\frac{P}{101.325},1),0\Bigl)$

------------------------------------------------------------------------------------------------------------------------------------------------

### Thermal Radiation

* Thermal radiation only happens in vacuums or very low pressures.
* Thermal radiation is exponential.

------------------------------------------------------------------------------------------------------------------------------------------------

## Mechanics

### Pressure Delta

* Pressure Δ is the difference between two pressures.
  * For example the difference between the two sides of a wall.

$PΔ = |P_1 - P_2|$

------------------------------------------------------------------------------------------------------------------------------------------------

## Fluid Mechanics

------------------------------------------------------------------------------------------------------------------------------------------------

## Electromagnetism

------------------------------------------------------------------------------------------------------------------------------------------------

## Acoustics

### Sound

* Sounds are less audible at lower pressure, and completely inaudible in a vacuum.
* Structures can block or dampen sounds.
* Sounds volume also weakens with distance.

------------------------------------------------------------------------------------------------------------------------------------------------

## Optics

------------------------------------------------------------------------------------------------------------------------------------------------
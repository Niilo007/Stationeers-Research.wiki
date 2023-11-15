* [Home](../wiki)
* [Autoignition](../wiki/Autoignition#Autoignition)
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

Amount(mol) = (Pressure(Pa) * Volume(m³)) / (Ideal Gas Constant * Temperature(K))    
Ideal Gas Constant = 8.3144

$n = (P \times V) \div (R \times T) $    
 
<br>

$n = \frac{P \times V}{R \times T}$   

------------------------------------------------------------------------------------------------------------------------------------------------

### Convection

Convection power can be calculated with the following formula:

E = `thermalconvection * 50 * RATIOONEATMOSPHERECLAMPED(pressure1) * RATIOONEATMOSPHERECLAMPED(pressure2) * (temperature1 - temperature2)`

$E = ThermalConvection \times 50 \times \min\bigl(\frac{P_1}{101.325},1\bigl) \times \min\bigl(\frac{P_2}{101.325},1\bigl) \times \Bigl(T_1 - T_2\Bigl)$

* "Thermal Convection" is listed in the stationpedia and wiki page of items.

------------------------------------------------------------------------------------------------------------------------------------------------

E = `CALCULATETHINGCONVECTION(convectionfactor, surfacearea, temperature1, temperature2, pressure1, pressure2)`

`CALCULATETHINGCONVECTION` = `GETCONVECTIONHEAT(surfacearea * RATIOONEATMOSPHERECLAMPED(pressure1) * RATIOONEATMOSPHERECLAMPED(pressure2),(temperature1),(temperature2)) * 0.5 * 1 * convectionfactor`

$E = \Biggl( 100 \times A \times \min\bigl(\frac{P_1}{101.325},1\bigl) \times \min\bigl(\frac{P_2}{101.325},1\bigl) \times \Bigl(T_1 - T_2\Bigl) \Biggl) \times 0.5 \times convectionfactor$

<br>

* "convectionfactor" is not the same value as "Thermal Convection".
  * convectionfactor * surfacearea  = "Thermal Convection".
  * "Thermal Convection" is listed in the stationpedia and wiki page of items.

------------------------------------------------------------------------------------------------------------------------------------------------

GETCONVECTIONHEAT = 100 * surfacearea * (temperature1 - temperature2)

$100 \times A \times (T_1 - T_2)$

<br>

* The value of surface area is not easily available in game.

------------------------------------------------------------------------------------------------------------------------------------------------

RATIOONEATMOSPHERECLAMPED = max(min(pressure / 101.325, 1), 0)

$max\Bigl(min(\frac{P}{101.325},1),0\Bigl)$

------------------------------------------------------------------------------------------------------------------------------------------------

## Mechanics

------------------------------------------------------------------------------------------------------------------------------------------------

## Fluid Mechanics

------------------------------------------------------------------------------------------------------------------------------------------------

## Electromagnetism

------------------------------------------------------------------------------------------------------------------------------------------------

## Acoustics

------------------------------------------------------------------------------------------------------------------------------------------------

## Optics

------------------------------------------------------------------------------------------------------------------------------------------------
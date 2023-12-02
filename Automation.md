* [Home](../wiki)
* [Automation](../wiki/Automation#Automation)


------------------------------------------------------------------------------------------------------------------------------------------------------

# Automation

```mermaid
graph TB

DeepDrill["Deep Drill"] --"Dirty Ore"--> Centrifuges --"Ore"--> OreStorage["Ore Storage"] --"Ore"--> Furnace --"Ingots"--> Production
Greenhouse --"Food Crops"--> FoodProduction["Food Production"]
Greenhouse --"Hay"--> Composting --"N2 & Vol "--> GasFiltration
Greenhouse --"O2"--> GasFiltration["Gas Filtration"] --"H2O"--> Composting 
GasFiltration --"H2O & CO2 & N2"--> Greenhouse 
GasFiltration --"Vol & O2"--> Furnace 
Production --"Empty Cans"--> FoodProduction
GasFiltration --"Vol & O2"-->Rockets
GasFiltration --"Vol & O2"--> H2Combustion["H2 Combustion"] --"Pol & Steam & CO2"--> GasFiltration


```

------------------------------------------------------------------------------------------------------------------------------------------------------


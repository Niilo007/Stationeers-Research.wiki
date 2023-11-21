<!--
Water bottle is 1.5 liters (need to confirm)
100% hydration is 1 liter, 1 liter is 55.5556 moles (need to confirm)
1.5 liters is 83.3333 moles (need to confirm)


    public override float BreathingEfficiency
    {
      get
      {
        if (this.IsArtificial)
          return 1f;
        return !((UnityEngine.Object) this.OrganLungs != (UnityEngine.Object) null) ? 0.0f : this.OrganLungs.AtmosphericEfficiency * this.OrganLungs.DamageEfficiency;
      }
    }


public override float MaxNutritionStorage => 50f;

    protected override void LifeDehydrate()
    {
      DynamicThing occupant = this.HelmetSlot.Occupant;
      bool flag = occupant is GasMask && !occupant.IsOpen;
      float num = Mathf.Max(0.1f, ((((!((UnityEngine.Object) this.SuitSlot.Occupant != (UnityEngine.Object) null) ? 0 : (this.SuitSlot.Occupant.InternalAtmosphere != null ? 1 : 0)) & (flag ? 1 : 0)) != 0 ? this.SuitSlot.Occupant.InternalAtmosphere.Temperature : GridController.World.AtmosphericsController.SampleGlobalAtmosphere(this.WorldGrid).Temperature) - Chemistry.Temperature.ZeroDegrees) / (float) Human.scaleRate);
      this.Hydration -= (Human._hydrationLossPerTick + Human._hydrationLossPerTick * num) * WorldManager.CurrentWorldSetting.DifficultySetting.HydrationRate * (this.OrganBrain.IsOnline ? 1f : WorldManager.CurrentWorldSetting.DifficultySetting.LifeFunctionLoggedOut);
      base.LifeDehydrate();
    }

    protected override void LifeNutrition()
    {
      this.Nutrition -= (float) ((double) this.MaxNutritionStorage / ((double) GameManager.TicksPerThirtyMinutes * 2.0) * (double) WorldManager.CurrentWorldSetting.DifficultySetting.HungerRate * (this.OrganBrain.IsOnline ? 1.0 : (double) WorldManager.CurrentWorldSetting.DifficultySetting.LifeFunctionLoggedOut));
      base.LifeNutrition();
    }
-->

* [Home](../wiki)
* [Entities](../wiki/Entities#Entities)
  * [Humans](../wiki/Entities#humans)
  * [H.E.M Droids](../wiki/Entities)
  * [Zrilians](../wiki/Entities)
  * [Animals](../wiki/Entities#animals)
    * [Chicken](../wiki/Entities#chicken)

----------------------------------------------------------------------------------------------------------------------------------------------------

# Entities

----------------------------------------------------------------------------------------------------------------------------------------------------

## Humans

* [](.)<details><summary>Show livable conditions:</summary>    
  ||||Ideal|||
  |:---:|:---:|:---:|:---:|:---:|:---:|
  |Temperature|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/TempLowCrit.png)<br>-10℃<br>Unsafe|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/TempLow.png)<br>0℃<br><br>|<br><br><br><br>10℃|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/TempHigh.png)<br>50℃<br>Unsafe|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/TempHighCrit.png)<br><br><br>
  |Pressure|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/PressLowCrit.png)<br>6.3kPa|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/PressLow.png)<br>20kPa|<br><br><br><br><br>101.325kPa|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/PressHigh.png)<br>303.975|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/PressHighCrit.png)<br>607.95kPa|
  |Oxygen [Partial Pressure]()|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/O2LowCrit.png)<br><br>|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/O2Low.png)<br>16kPa|<br><br><br><br><br>25kPa||||
  |Pollutants [Partial Pressure]()|||<br><br><br><br><br>0kPa|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/Toxins.png)<br>0.5kPa<br>|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/ToxinsCrit.png)<br>1kPa<br>Unsafe</br>||||
  * Temperatures outside of the safe range will cause lung damage.
  * Water consumption is minimized at 10℃, temperatures colder than this will give no further benefit.

| Human |||
| --- | --- |--- |
| ![]()| |![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Entity%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable | ❌ | ||
|Prefab Hash| 294335127  
|Prefab Name| 
|______________ **Item** ______________| ____________| ____________
| Stack Size |  | ||
| [Class](../wiki/Item-Classes#item-classes) | Entity |13  
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default | 0
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature |  |
| [Autoignition](../wiki/Autoignition) Temperature |  |
|____________ **Internal** ____________| ____________| ____________
| Volume | 6 l |
| Max Pressure |  |
| Convection | 
| Radiation | 
|__________ **Metabolism** __________| ____________| ____________
| Consumed (Stationeer) | [Oxygen](../wiki/Gasses#Oxygen)         | 207.20 mol/h
| Produced (Stationeer) | [Carbon Dioxide](../wiki/Gasses#carbon-dioxide) | 103.60 mol/h 
| Hydration Storage     | 1 l
| Nutrition Storage     | 50

|Slot| Name |  [Class](../wiki/Item-Classes)| Icon |
| --- | --- | --- | --- |
| 0  | ? Hand| 
| 1  | ? Hand| 
| 2  | | [Helmet](../wiki/Helmets) | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Helmet%2070x70.png)
| 3  | | [Suit](../wiki/Suits) |![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Suit%2070x70.png)
| 4  | | [Back]() | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Back%2070x70.png)
| 5  |Brain|[Organ]()|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Organ%2070x70.png)
| 6  | | [Uniform]() | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Uniform%2070x70.png)
| 7  |Lungs|[Organ]()|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Organ%2070x70.png)
| 8  | | [Belt]() |![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Belt%2070x70.png)

<!--
||||
|---|---|---|
|Hydration Storage|5?|1l|
|Lung Volume||6l|
|Nutrition Storage||50[*]()|
-->

----------------------------------------------------------------------------------------------------------------------------------------------------

## Animals

----------------------------------------------------------------------------------------------------------------------------------------------------

### Chicken

* Chickens can survive about 3 days without food.
* When chickens are hungry, they will eat food from the floor by pecking.
  * They will also eat out of a persons hand.
* [](.)<details><summary>Valid food items:</summary>    
  * [Corn](../wiki/Plants#corn)
  * [Wheat](../wiki/Plants#Wheat)
  * [Soybean](../wiki/Plants#Soybean)

| Chicken |||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/NPCs/NpcChicken.png)| |![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Entity%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable | ❌ | ||
|Prefab Hash| 399074198
|Prefab Name| NpcChicken
|______________ **Item** ______________| ____________| ____________
| Stack Size |  | ||
| [Class](../wiki/Item-Classes#item-classes) | Entity |13  
| [SortingClass](../wiki/Item-Classes#sorting-classes) | 
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |
|____________ **Internal** ____________| ____________| ____________
| Volume | 3 l |
| Max Pressure |  |
| Convection | 0.149
| Radiation | 0.149
|__________ **Metabolism** __________| ____________| ____________
| Consumed | [Oxygen](../wiki/Gasses#oxygen)         | 51.82 mol/h
| Produced | [Carbon Dioxide](../wiki/Gasses#carbon-dioxide) | 25.91 mol/h 
| Hydration Storage     | 
| Nutrition Storage     | 

|Slot| Name |  [Class](../wiki/Item-Classes)| Icon |
| --- | --- | --- | --- |
| 0  |Brain|[Organ]()|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Organ%2070x70.png)

----------------------------------------------------------------------------------------------------------------------------------------------------

| Chick |||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/NPCs/NpcChick.png)| |![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Entity%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable | ❌ | ||
|Prefab Hash| 155856647
|Prefab Name| NpcChick
|______________ **Item** ______________| ____________| ____________
| Stack Size |  | ||
| [Class](../wiki/Item-Classes#item-classes) | Entity |13  
| [SortingClass](../wiki/Item-Classes#sorting-classes) | 
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |
|____________ **Internal** ____________| ____________| ____________
| Volume | 3 l |
| Max Pressure |  |
| Convection | 0.037
| Radiation | 0.037
|__________ **Metabolism** __________| ____________| ____________
| Consumed | [Oxygen](../wiki/Gasses#oxygen)         | 51.82 mol/h
| Produced | [Carbon Dioxide](../wiki/Gasses#carbon-dioxide) | 25.91 mol/h 
| Hydration Storage     | 
| Nutrition Storage     | 

|Slot| Name |  [Class](../wiki/Item-Classes)| Icon |
| --- | --- | --- | --- |
| 0  |Brain|[Organ]()|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Organ%2070x70.png)

----------------------------------------------------------------------------------------------------------------------------------------------------
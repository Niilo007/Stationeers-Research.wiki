<!--
Water bottle is 1.5 liters 
100% hydration is 1 liter, 1 liter is 55.5556 moles 
1.5 liters is 83.3333 moles 


    public override float BreathingEfficiency
    {
      get
      {
        //...//
        return !((UnityEngine.Object) this.OrganLungs != (UnityEngine.Object) null) ? 0.0f : this.OrganLungs.AtmosphericEfficiency * this.OrganLungs.DamageEfficiency;
      }}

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
  * [Human](../wiki/Entities#human)
  * [Zrilian](../wiki/Entities#zrilian)
  * [H.E.M. Droid](../wiki/Entities#hem-droid)
  * [Animals](../wiki/Entities#animals)
    * [Chicken](../wiki/Entities#chicken)

----------------------------------------------------------------------------------------------------------------------------------------------------

# Entities

----------------------------------------------------------------------------------------------------------------------------------------------------

<!--
    public static float ToxicPartialPressureForDamage = 1f;

    protected override bool N2OExceedsSafeLimit(out float stunDamage)
    {
      switch (this.Species)
      {
        case Species.Human:
          stunDamage = this.LungAtmosphere.PartialPressureN2O / 5f;
          return (double) stunDamage > 1.0;
        //...//
      }}

    public bool IsColdCritical()
    {
      //...//
      switch (this._human.Species)
      {
        case Species.Human:
        //...//
          return (double) this._temperature < (double) Chemistry.Temperature.ZeroDegrees - 10.0;
        //...//
      }}

    public bool IsColdCaution()
    {
      //...//
      switch (this._human.Species)
      {
        case Species.Human:
        //...//
          return !this.IsColdCritical() && (double) this._temperature < (double) Chemistry.Temperature.ZeroDegrees;
        //...//
      }}

    public bool IsHotCritical()
    {
      //...//
      switch (this._human.Species)
      {
        case Species.Human:
        //...//
          return (double) this._temperature > (double) Chemistry.Temperature.ZeroDegrees + 80.0;
        //...//
      }}

    public bool IsHotCaution()
    {
      //...//
      switch (this._human.Species)
      {
        case Species.Human:
        //...//
          return !this.IsHotCritical() && (double) this._temperature > (double) Chemistry.Temperature.ZeroDegrees + 50.0;
        //...//
      }}
-->

## Human

* [](.)<details><summary>Show livable conditions:</summary>    
  ||||Ideal|||
  |:---:|:---:|:---:|:---:|:---:|:---:|
  |Temperature|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/TempLowCrit.png)<br>-10℃<br>Unsafe|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/TempLow.png)<br>0℃<br><br>|<br><br><br><br>10℃|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/TempHigh.png)<br>50℃<br>Unsafe|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/TempHighCrit.png)<br>80℃<br><br>
  |Pressure|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/PressLowCrit.png)<br>6.3kPa|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/PressLow.png)<br>20kPa|<br><br><br><br><br>101.325kPa|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/PressHigh.png)<br>303.975|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/PressHighCrit.png)<br>607.95kPa|
  |Oxygen <br>Quality|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/O2LowCrit.png)<br>0.75<br>|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/O2Low.png)<br>1|<br><br><br><br><br>1||||
  |Oxygen <br>[Partial Pressure]()||16kPa|25kPa||||
  |Pollutants<br> + <br>Volatiles <br>[Partial Pressure]()|||<br><br><br><br>0kPa|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/Toxins.png)<br>0.5kPa<br><br>|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/ToxinsCrit.png)<br>1kPa<br>Unsafe||||
  |[Nitrous Oxide]() <br>Partial Pressure ||||| 5kPa<br>Unsafe
  * Short exposures to toxins, that cause small amounts of damage, will heal over time.
  * Temperatures outside of the safe range will cause lung damage.
    * Extreme temperatures cause burns on the lungs, That do not heal naturally, Unless exposure was very short.
  * Vacuums cause lung damage at a fast rate.
  * Water consumption is minimized at 10℃, temperatures colder than this will give no further benefit.
  * Humans can survive with 16kPa partial pressure of oxygen, if lungs are healthy.

| Human |||
| --- | --- |--- |
| ![]()| |![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Entity%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌
| Prefab Hash | 294335127  
| Prefab Name | 
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 
| [Class](../wiki/Item-Classes#item-classes)           | Entity  | 13  
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default | 0
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           |  
| [Autoignition](../wiki/Autoignition) Temperature |  
|__________ **Metabolism** __________| ____________| ____________
| Consumed (Stationeer) | [Oxygen](../wiki/Gasses#Oxygen)                 | 207.20 mol/h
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

### Brain

* [](.)<details><summary>Health effects:</summary>    
  * No oxygen:
    * Causes suffocation damage to the brain and a loss of consciousness.
    * Recovery:
      * If suffocation damage is greater than 50, it will not heal naturally.

| Brain |||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Organ/OrganBrain.png)| |![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Organ%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable   | 
| Prefab Hash |   
| Prefab Name | 
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 
| [Class](../wiki/Item-Classes#item-classes)           |   
| [SortingClass](../wiki/Item-Classes#sorting-classes) | 
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           |  
| [Autoignition](../wiki/Autoignition) Temperature |  
|__________ **Metabolism** __________| ____________| ____________
| Consumed (Stationeer) | [Oxygen](../wiki/Gasses#Oxygen)                 |  
| Produced (Stationeer) | [Carbon Dioxide](../wiki/Gasses#carbon-dioxide) | 0 mol/h 

----------------------------------------------------------------------------------------------------------------------------------------------------

### Lungs 

* [](.)<details><summary>Health effects:</summary>    
  * Exposure to a [vacuum]():
    * Causes damage to the lungs:
      * Brute: 0.6
      * Burn: 0.4
    * Recovery:
      * Will heal on its own if exposure is short enough.
        * If brute damage is less than 10, it will heal.
  * Exposure to [toxins]():
    * Causes damage to the lungs:
      * Toxic: 0.2 for every kPa of [partial pressure]().
    * Recovery:
      * If accumulated damage is less than 50, will fully heal naturally. (At a rate of 0.1)
  * Exposure to extreme temperatures (-10℃, 50℃):
    * Causes burns on the lungs:
      * Temperature dependent rate.
    * Recovery:
      * If accumulated damage is less than 10, will fully heal on its own.

| Lungs |||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Organ/OrganLungs.png)| |![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Organ%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable   | 
| Prefab Hash |   
| Prefab Name | 
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 
| [Class](../wiki/Item-Classes#item-classes)           |   
| [SortingClass](../wiki/Item-Classes#sorting-classes) | 
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           |  
| [Autoignition](../wiki/Autoignition) Temperature |  
|____________ **Internal** ____________| ____________| ____________
| Volume       | 6 l |
| Max Pressure |     |
| Convection   | 
| Radiation    | 

----------------------------------------------------------------------------------------------------------------------------------------------------

<!--
    protected override bool N2OExceedsSafeLimit(out float stunDamage)
    {
      switch (this.Species)
      {
        //...//
        case Species.Zrilian:
          stunDamage = this.LungAtmosphere.PartialPressureN2O / 16f;
          return (double) stunDamage > 1.0;
        //...//
      }}

    public bool IsColdCritical()
    {
      //...//
      switch (this._human.Species)
      {
        //...//
        case Species.Zrilian:
          return (double) this._temperature < (double) Chemistry.Temperature.ZeroDegrees - 10.0;
        //...//
      }}

    public bool IsColdCaution()
    {
      //...//
      switch (this._human.Species)
      {
        //...//
        case Species.Zrilian:
          return !this.IsColdCritical() && (double) this._temperature < (double) Chemistry.Temperature.ZeroDegrees;
        //...//
      }}

    public bool IsHotCritical()
    {
      //...//
      switch (this._human.Species)
      {
        //...//
        case Species.Zrilian:
          return (double) this._temperature > (double) Chemistry.Temperature.ZeroDegrees + 80.0;
        //...//
      }}

    public bool IsHotCaution()
    {
      //...//
      switch (this._human.Species)
      {
        //...//
        case Species.Zrilian:
          return !this.IsHotCritical() && (double) this._temperature > (double) Chemistry.Temperature.ZeroDegrees + 50.0;
        //...//
      }}
-->

## Zrilian

| Zrilian |||
| --- | --- |--- |
| ![]()| |![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Entity%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌
| Prefab Hash | 
| Prefab Name | 
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 
| [Class](../wiki/Item-Classes#item-classes)           | Entity  | 13  
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default | 0
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           |  
| [Autoignition](../wiki/Autoignition) Temperature |  
|__________ **Metabolism** __________| ____________| ____________
| Consumed (Stationeer) | 
| Produced (Stationeer) | 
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

----------------------------------------------------------------------------------------------------------------------------------------------------

### Lungs 

* [](.)<details><summary>Health effects:</summary>    
  * Exposure to a [vacuum]():
    * Causes damage to the lungs:
      * Brute: 0.6
      * Burn: 0.4
    * Recovery:
      * Will heal on its own if exposure is short enough.
        * If brute damage is less than 10, it will heal.
  * Exposure to extreme temperatures (-20℃, 80℃):
    * Causes burns on the lungs:
      * Temperature dependent rate.
    * Recovery:
      * If accumulated damage is less than 10, will fully heal on its own.

| Lungs |||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Organ/OrganLungsZrilian.png)| |![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Organ%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable   | 
| Prefab Hash |   
| Prefab Name | 
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 
| [Class](../wiki/Item-Classes#item-classes)           |   
| [SortingClass](../wiki/Item-Classes#sorting-classes) | 
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           |  
| [Autoignition](../wiki/Autoignition) Temperature |  
|____________ **Internal** ____________| ____________| ____________
| Volume       | 6 l |
| Max Pressure |     |
| Convection   | 
| Radiation    | 

----------------------------------------------------------------------------------------------------------------------------------------------------

<!--
    public BatteryCell RobotBattery
    {
      get
      {
        if ((UnityEngine.Object) this._robotBattery == (UnityEngine.Object) null || this._robotBattery.IsEmpty)
        {
          if (this.LeftHandSlot.Occupant is BatteryCell occupant5 && !occupant5.IsEmpty)
            return occupant5;
          if (this.RightHandSlot.Occupant is BatteryCell occupant6 && !occupant6.IsEmpty)
            return occupant6;
        }
        return this._robotBattery;
      }
      private set => this._robotBattery = value;
    }

    public override bool IsArtificial => this.Species == Species.Robot;

    public override float BreathingEfficiency
    {
      get
      {
        if (this.IsArtificial)
          return 1f;
        //...//
      }}

    protected override bool N2OExceedsSafeLimit(out float stunDamage)
    {
      switch (this.Species)
      {
        default:
          stunDamage = 0.0f;
          return false;
      }}

    public bool IsColdCritical()
    {
      //...//
      switch (this._human.Species)
      {
        //...//
        default:
          return false;
      }}

    public bool IsColdCaution()
    {
      //...//
      switch (this._human.Species)
      {
        //...//
        default:
          return false;
      }}

    public bool IsHotCritical()
    {
      //...//
      switch (this._human.Species)
      {
        //...//
        default:
          return false;
      }}

    public bool IsHotCaution()
    {
      //...//
      switch (this._human.Species)
      {
        //...//
        default:
          return false;
      }}
-->

## H.E.M. Droid

| H.E.M. Droid |||
| --- | --- |--- |
| ![]()| |![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Entity%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌
| Prefab Hash | 
| Prefab Name | 
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 
| [Class](../wiki/Item-Classes#item-classes)           | Entity  | 13  
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default | 0
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           |  
| [Autoignition](../wiki/Autoignition) Temperature |  

|Slot| Name |  [Class](../wiki/Item-Classes)| Icon |
| --- | --- | --- | --- |
| 0  | ? Hand| 
| 1  | ? Hand| 
| 2  | | [Helmet](../wiki/Helmets) | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Helmet%2070x70.png)
| 3  | | [Suit](../wiki/Suits) |![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Suit%2070x70.png)
| 4  | | [Back]() | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Back%2070x70.png)
| 5  |Brain|[Organ]()|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Organ%2070x70.png)
| 6  | | [Battery]() | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Battery%2070x70.png)
| 7  |Lungs|[Organ]()|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Organ%2070x70.png)
| 8  | | [Belt]() |![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Belt%2070x70.png)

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
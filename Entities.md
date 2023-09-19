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
* Entities
  * [Humans](../wiki/Entities#humans)
  * [H.E.M Droids](../wiki/Entities)
  * [Zrilians](../wiki/Entities)

------------------------------------------------------------------------------------------------------------------------------------

# Humans

Prefab Hash: 294335127  
Class: 13  
Sorting Class: 0

||||Ideal|||
|:---:|:---:|:---:|:---:|:---:|:---:|
|Temperature|-10℃<br>Unsafe</br>|0℃|10℃|50℃<br>Unsafe</br>|
||![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/TempLowCrit.png)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/TempLow.png)||![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/TempHigh.png)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/TempHighCrit.png)
|Pressure||20kPa|101.325kPa|607.95kPa|
||![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/PressLowCrit.png)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/PressLow.png)||![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/PressHigh.png)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/PressHighCrit.png)
|Oxygen [Partial Pressure]()||16kPa|25kPa||||
||![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/O2LowCrit.png)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/O2Low.png)|
|Pollutants [Partial Pressure]()|||0kPa|0.5kPa|1kPa<br>Unsafe</br>||||
|||||![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/Toxins.png)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/ToxinsCrit.png)
* Temperatures outside of the safe range will cause lung damage.
* Water consumption is minimized at 10℃, temperatures colder than this will give no further benefit.

||||
|---|---|---|
|Hydration Storage|5?|1l|
|Lung Volume||6l|
|Nutrition Storage||50[*]()|

------------------------------------------------------------------------------------------------------------------------------------
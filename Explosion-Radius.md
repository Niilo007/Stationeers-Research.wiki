<!-- FurnaceBase
    public override void Explode()
    {
      base.Explode();
      if (!GameManager.RunSimulation || !this.InternalAtmosphere.IsAboveArmstrong())
        return;
      double num1 = (double) this.ExplosionForce * (double) this.InternalAtmosphere.PressureGassesAndLiquids / 60795.0;
      float num2 = Mathf.Clamp((float) ((double) this.ExplosionRadius * (double) this.InternalAtmosphere.PressureGassesAndLiquids / 60795.0), 0.0f, this.MaxExplosionRadius);
      Vector3 position = this.Position;
      double num3 = (double) num2;
      Explosion.Explode((float) num1, position, (float) num3);
      AtmosphericEventInstance.CloneGlobalAddGasMix(this.WorldGrid, new GasMixture(this.InternalAtmosphere.GasMixture));
      AtmosphericEventInstance.Reset(this.InternalAtmosphere);
    }

    public bool IsAboveArmstrong()
    {
      if ((double) this.PressureGassesAndLiquids > (double) Chemistry.ArmstrongLimit)
        return true;
      return this.Mode == AtmosphereHelper.AtmosphereMode.Network && (double) this.LiquidVolumeRatio > 9.99999974737875E-05;
    }
-->
* MAX_PRESSURE_DELTA = 60795.0 kPa
* if Pressuredelta > MAX_PRESSURE_DELTA random chance to explode if has not already exploded
* HandlePressureCheck doesnt run if there is no open grid
* Emits stress sound above 40124.703125 kPa pressure delta
* Can only explode above ArmstrongLimit
* ExplosionForce = 1850
* ExplosionRadius = 5
* MaxExplosionRadius = 10
* num1 = ExplosionForce * Pressure / MAX_PRESSURE_DELTA
* num2 = max(min(ExplosionRadius * Pressure / MAX_PRESSURE_DELTA, MaxExplosionRadius),0)
* num3 = num2
* Run Explode(force, pos, radius)
* Run Explode(num1, pos, num3)
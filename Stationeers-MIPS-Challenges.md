* [Home](../wiki)
* [Programmable Chips](../wiki/Programmable-Chips)
* [Logic Types](../wiki/Logic-Types)
* [Item Classes](../wiki/Item-Classes)
* [Stationeers MIPS](../wiki/Stationeers-MIPS#Stationeers-MIPS)
* [Stationeers MIPS Challenges](../wiki/Stationeers-MIPS-Challenges#Stationeers-MIPS-Challenges)
  * [Beginner](#Beginner)
  * [Intermediate](#Intermediate)
  * [Advanced](#Advanced)
  * [Expert](#Expert)
  * [Master](#Master)

----------------------------------------------------------------------------------------------------------------------------------------------------

# Stationeers MIPS Challenges

----------------------------------------------------------------------------------------------------------------------------------------------------

## Beginner

### Simple Temperature Control

**Components:**
* [Structure (IC Housing)](../wiki/Programmable-Chips#structure-ic-housing)
* [Structure (Gas Sensor)](../wiki/Sensors#structure-gas-sensor)
* [Structure (Wall Cooler)](../wiki/Kit-(Wall-Cooler)#structure-wall-cooler)
* [Structure (Wall Heater)]()

```python
alias dGasSensor d0
alias dWallHeater d1
alias dWallCooler d2
Main:
  # Program that maintains room temperature between 18C-22C
  yield
j Main
```
* []()<details><summary>Tips:</summary>   
  * []()<details><summary>Tip 1:</summary>   
    * []()<details><summary>Get the [Temperature](../wiki/Logic-Types#temperature) variable from the sensor:</summary>
      ```python
      l r0 dGasSensor Temperature
      ```
      </details>
    </details>
  * []()<details><summary>Tip 2:</summary>   
    * []()<details><summary>Use [conditionals](../wiki/Stationeers-MIPS#conditionals):</summary>
      ```python
      sgt r0 r0 22
      ```
      ```python
      slt r0 r0 18
      ```
      ```python
      sge r0 r0 22
      ```
      ```python
      sle r0 r0 18
      ```
       </details>
     </details>
  * []()<details><summary>Tip 3:</summary>   
    * []()<details><summary>Control the devices On/Off:</summary>
      ```python
      s dWallHeater On r0
      ```
    </details>
  </details>
</details>

* []()<details><summary>Solutions:</summary>   
  * []()<details><summary>Solution 1:</summary>   
      ```python
      alias dGasSensor d0
      alias dWallHeater d1
      alias dWallCooler d2
      alias rTemperature.C r15
      Main:
        l r0 dGasSensor Temperature
        sub rTemperature.C r0 273.15 #Convert from K to C
        sle r0 rTemperature.C 18
        s dWallHeater On r0
        sge r0 rTemperature.C 22
        s dWallCooler On r0
        yield
      j Main
      ```
    </details>
</details>

### Filtration Unit Filter Alarm

**Components:**
* [Structure (Filtration)](../wiki/Kit-%28Atmospherics%29#structure-filtration)
* [Structure (Flashing Light)]()

```python
alias dFiltrationUnit db
alias dFlashingLight d0
Main:
  # Program that stops the filtration machine if total filter durability is below 3%.
  # And turns on a flashing light
  # the filtration will start up again when total durability of the filters is greater than 3%.
  # And the flashing light will stop
  yield
j Main
```
* []()<details><summary>Tips:</summary>   
  * []()<details><summary>Tip 1:</summary>   
    * []()<details><summary>Read the durability of the filters:</summary>
      ```python
      ls r0 dFiltrationUnit 0 Quantity
      ls r1 dFiltrationUnit 1 Quantity
      ```
      </details>
    </details>
  * []()<details><summary>Tip 2:</summary>   
    * []()<details><summary>Control the light with [On]():</summary>
      ```python
      s dFlashingLight On r0
      ```
       </details>
     </details>
  * []()<details><summary>Tip 3:</summary>   
    * []()<details><summary>Control the Filtration unit with [Mode]():</summary>
      ```python
      s dFiltrationUnit Mode r0
      ```
    </details>
  </details>
</details>

* []()<details><summary>Solutions:</summary>   
  * []()<details><summary>Solution 1:</summary>   
      ```python
      alias dFiltrationUnit db
      alias dFlashingLight d0
      alias rFilterTotalHealth r15
      Main:
        ls r0 dFiltrationUnit 0 Quantity
        ls r1 dFiltrationUnit 1 Quantity
        add rFilterTotalHealth r0 r1
        slt r0 rFilterTotalHealth 3
        s dFlashingLight On r0
        seqz r0 r0 
        s dFiltrationUnit Mode r0
        yield
      j Main 
      ```
    </details>
</details>

----------------------------------------------------------------------------------------------------------------------------------------------------

## Intermediate

----------------------------------------------------------------------------------------------------------------------------------------------------

## Advanced

<!--
```python
Do.RobotMode.MoveToTarget:
s db Mode RobotMode.MoveToTarget
  l r0 db PositionY #Get current vertical coordinate
  sub r0 r0 0.25    #Correct for height error
  s db TargetY r0   #Update vertical target coordinate
  yield
  l r0 db Mode             #Check current mode
  beq r0 RobotMode.None ra #Exit loop when at target (Mode = 0)
jr -6 
```
-->

----------------------------------------------------------------------------------------------------------------------------------------------------

## Expert

----------------------------------------------------------------------------------------------------------------------------------------------------

## Master

----------------------------------------------------------------------------------------------------------------------------------------------------
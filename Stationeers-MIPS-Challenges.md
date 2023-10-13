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

----------------------------------------------------------------------------------------------------------------------------------------------------

## Intermediate

----------------------------------------------------------------------------------------------------------------------------------------------------

## Advanced

----------------------------------------------------------------------------------------------------------------------------------------------------

## Expert

----------------------------------------------------------------------------------------------------------------------------------------------------

## Master

----------------------------------------------------------------------------------------------------------------------------------------------------
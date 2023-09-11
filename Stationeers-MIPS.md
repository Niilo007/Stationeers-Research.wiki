* [Home](../wiki)
* [Programmable Chips](../wiki/Programmable-Chips)
* [Logic Devices](../wiki/Logic-Devices)
* [Logic Types](../wiki/Logic-Types)
* [Item Classes](../wiki/Item-Classes)
* [Stationeers MIPS](#Stationeers-MIPS)
  * [Pins](#Pins)
  * [Registers](#Registers)
  * [I/O](#io)
  * [Jumping](#Jumping)
  * [Branching](#Branching)
  * [Math](#Math)
  * [Bitwise Operations](#Bitwise-Operations)
  * [Bit Shifting](#Bit-Shifting)

----------------------------------------------------------------------------------------------------------------------------------------------------

# Stationeers MIPS

## Pins
`db`  Device Base    
`d0`  
`d1`  
`d2`  
`d3`   
`d4`   
`d5`  

## Registers
`ra` Return Adress   
`sp` Stack Pointer    
`r0`  
`r1`  
`r2`  
`r3`   
`r4`  
`r5`  
`r6`  
`r7`  
`r8`  
`r9`  
`r10`  
`r11`  
`r12`  
`r13`  
`r14`   
`r15`    

## I/O
### Save
`s` Save `s d₁ Variable r₁`   
`sb` Save Batch `sb HASH("") Variable r₁`   
`sbn` Save Batch Named `sbn HASH("") HASH("") Variable r₁`   
`ss` Save Slot `ss d₁ Slot Variable r₁`   
`sbs` Save Batch Slot `sbs HASH("") Slot Variable r₁`   

### Load
`l` Load `l r₁ d₁ Variable`   
`lb` Load Batch `lb r₁ HASH("") Variable BatchMode`    
`lbn` Load Batch Named `lb r₁ HASH("") HASH("") Variable BatchMode`    
`ls` Load Slot `ls r₁ d₁ Slot Variable`  
`lbs` Load Batch Slot `lbs r₁ HASH("") Slot Variable BatchMode`  
`lbns` Load Batch Named Slot `lbns r₁ HASH("") HASH("") Slot Variable BatchMode`  

## Jumping
`j` Jump   
`jal` Jump & Store Return Address Line    
`jr` Jump Relative

## Branching
`beq` Branch Equal    
`beqal` Branch Equal & Store Return Address Line     
`breq` Branch Relative Equal

## Math
`add` Add `r₁ = r₂ + r₃`    
`sub` Subtract `r₁ = r₂ - r₃`    
`mul` Multiply `r₁ = r₂ * r₃`    
`div` Divide `r₁ = r₂ / r₃`  
`sqrt` Square Root `r₁ = √r₂`  

## Bitwise Operations
### and
```
and r0 %0101 %0110
#r0 = %0100 = 4
s db Setting r0
```
### or
```
or r0 %0101 %0110
#r0 = %0111 = 7
s db Setting r0
```
### not
```
not r0 %0101
#r0 = %1010 = -6
s db Setting r0
```

## Bit Shifting
### sll
```
sll r0 %0000_1111 4 # = 15
#r0 = %1111_0000 = 240
s db Setting r0
```
```
sll r0 %1111_0000 4 # = 240
#r0 = %1111_0000_0000 = 3840
s db Setting r0
```
### srl
```
srl r0 %1111_0000 4 # = 240
#r0 = %0000_1111 = 15
s db Setting r0
```
```
srl r0 %0000_1111 4 # = 15
#r0 = %0000_0000 = 0
s db Setting r0
```
### sla
```
sla r0 %0000_0001 1 # = 1
#r0 = %0000_0010 = 2
s db Setting r0
```
```
sla r0 %0000_1111 4 # = 15
#r0 = %1111_0000 = 240
s db Setting r0
```
### sra
```
sra r0 %1111_0000 4 # = 240
#r0 = %0000_1111 = 15
s db Setting r0
```
```
sra r0 %0000_1111 4 # = 15
#r0 = %0000_0000 = 0
s db Setting r0
```

----------------------------------------------------------------------------------------------------------------------------------------------------
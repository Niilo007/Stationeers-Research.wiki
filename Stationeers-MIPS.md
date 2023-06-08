# Pins
`db`  Device Base    
`d0`  
`d1`  
`d2`  
`d3`   
`d4`   
`d5`  

# Registers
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

# I/O
## Save
`s` Save  
`sb` Save Batch   
`sbn` Save Batch Named   
## Load
`l` Load  
`lb` Load Batch   
`lbn` Load Batch Named   
# Jumping
`j` Jump   
`jal` Jump & Store Return Address Line    
`jr` Jump Relative

# Branching
`beq` Branch Equal    
`beqal` Branch Equal & Store Return Address Line     
`breq` Branch Relative Equal

# Bitwise Operations
## and
```
and r0 %0101 %0110
#r0 = %0100 = 4
s db Setting r0
```
## or
```
or r0 %0101 %0110
#r0 = %0111 = 7
s db Setting r0
```
## not
```
not r0 %0101
#r0 = %1010 = -6
s db Setting r0
```

# Bit Shifting
## sll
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
## srl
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
## sla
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
## sra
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
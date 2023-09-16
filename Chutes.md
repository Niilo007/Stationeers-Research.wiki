* [Home](../wiki)


------------------------------------------------------------------------------------------------------------------------------------------

# Experiments
```mermaid
flowchart TB
    World -.- Inlet&nbspY
    Inlet&nbspY ===CS1_A---CS1_B=== Inlet&nbspX
    World -.- Inlet&nbspX
```
```mermaid
stateDiagram
    IY: Inlet&nbspY
    IX: Inlet&nbspX
    X1: CS1_B
    X2: CS1_B
    Y1: CS1_A
    Y2: CS1_A

    [*] --> IY
    IY --> Y1
    Y1 --> X1
    X1 --> X1


    [*] --> IX
    IX --> X2
    X2 --> Y2
    Y2 --> Y2
```
---
```mermaid
flowchart TB
    World -.- Inlet&nbspY
    Inlet&nbspY ===CS1_A---CS1_B=== Outlet&nbspX
    World -.- Outlet&nbspX
```
```mermaid
stateDiagram
    IY: Inlet&nbspY
    OX: Outlet&nbspX
    X1: CS1_B
    Y1: CS1_A

    [*] --> IY
    IY --> Y1
    Y1 --> X1
    X1 --> OX
    OX --> [*]
```
---
```mermaid
flowchart TB
    World -.- Inlet&nbspY
    Inlet&nbspY===CS1_A---CS1_B === Junction_In_1===Junction===Junction_Out === CS3_A---CS3_B===Outlet&nbspX
    Inlet&nbspX===CS2_A---CS2_B === Junction_In_2===Junction
    World -.- Inlet&nbspX
    World -.- Outlet&nbspX
```
```mermaid
stateDiagram
    [*] --> Inlet&nbspY
    Inlet&nbspY --> CS1_A
    CS1_A-->CS1_B
    CS1_B --> Junction_In_1
    Junction_In_1 --> Junction
    Junction --> Junction_Out
    Junction_Out --> CS3_A
    CS3_A --> CS3_B
    CS3_B --> Outlet&nbspX
    Outlet&nbspX --> [*]
    [*] --> Inlet&nbspX
    Inlet&nbspX--> CS2_A
    CS2_A --> CS2_B
    CS2_B --> Junction_In_2
    Junction_In_2 --> Junction
```
---
```mermaid
flowchart TB
    World -.- Inlet&nbspY
    World -.- Inlet&nbspX
    World -.- Outlet&nbspX === Junction_In_2
    Junction_In_2 === Junction
    Junction === Junction_Out
    Junction_Out === Inlet&nbspY
    Junction_In_1 === Junction
    Inlet&nbspX ===CS1_A---CS1_B=== Junction_In_1
```
```mermaid
stateDiagram
  [*] --> Inlet&nbspX
  Inlet&nbspX --> CS1_A
  CS1_A--> CS1_B
  CS1_B--> Junction_In_1
  Junction_In_1 --> Junction
  [*] --> Inlet&nbspY
  Inlet&nbspY --> Junction_Out
  Junction_Out --> Junction
  Junction --> Junction_In_2 
  Junction_In_2 --> Outlet&nbspX
  Outlet&nbspX --> [*]
```
---
```mermaid
flowchart TB
    World -.- Inlet&nbspY
    World -.- Inlet&nbspX
    World -.- Outlet&nbspX === Junction_In_2
    Junction_In_2 === Junction
    Junction === Junction_Out
    Junction_Out === CS2_A --- CS2_B
    CS2_B === Inlet&nbspY
    Junction_In_1 === Junction
    Inlet&nbspX ===CS1_A---CS1_B=== Junction_In_1
```
```mermaid
stateDiagram
  [*] --> Inlet&nbspX
  Inlet&nbspX --> CS1_A
  CS1_A--> CS1_B
  CS1_B--> Junction_In_1
  Junction_In_1 --> Junction
  [*] --> Inlet&nbspY
  Inlet&nbspY --> CS2_B
  CS2_B --> CS2_A
  CS2_A --> CS2_A
  Junction --> Junction_In_2 
  Junction_In_2 --> Outlet&nbspX
  Outlet&nbspX --> [*]
```
---
```mermaid
flowchart TB
    World -.- Inlet === Junction_In_2
    World -.- Outlet&nbspX === Junction_Out
    World -.- Outlet&nbspY === Junction_In_1
    Junction_In_2 === Junction
    Junction === Junction_Out
    Junction_In_1 === Junction
```
```mermaid
stateDiagram
    [*] --> Inlet 
    Inlet --> Junction_In_2
    Junction_In_2 --> Junction 
    Junction --> Junction_In_1 : Unknown
    Junction --> Junction_Out : Unknown
    Junction_In_1 --> Outlet&nbspY
    Junction_Out --> Outlet&nbspX
    Outlet&nbspY --> [*]
    Outlet&nbspX --> [*]
```
---
```mermaid
flowchart TB
    World -.- Inlet === Junction_In_1
    World -.- Outlet&nbspX === Junction_Out
    World -.- Outlet&nbspY === Junction_In_2
    Junction_In_2 === Junction
    Junction === Junction_Out
    Junction_In_1 === Junction
```
```mermaid
stateDiagram
    [*] --> Inlet 
    Inlet --> Junction_In_1
    Junction_In_1 --> Junction 
    Junction --> Junction_In_2 : Unknown
    Junction --> Junction_Out : Unknown
    Junction_In_2 --> Outlet&nbspY
    Junction_Out --> Outlet&nbspX
    Outlet&nbspY --> [*]
    Outlet&nbspX --> [*]
```
---
```mermaid
flowchart TB
    World -.- Inlet === Junction_Out
    World -.- Outlet&nbspX === Junction_In_1
    World -.- Outlet&nbspY === Junction_In_2
    Junction_In_2 === Junction
    Junction === Junction_Out
    Junction_In_1 === Junction
```
```mermaid
stateDiagram
    [*] --> Inlet 
    Inlet --> Junction_Out
    Junction_Out --> Junction 
    Junction --> Junction_In_1 : Unknown
    Junction --> Junction_In_2 : Unknown
    Junction_In_1 --> Outlet&nbspX
    Junction_In_2 --> Outlet&nbspY
    Outlet&nbspX --> [*]
    Outlet&nbspY --> [*]
```
---
```mermaid
flowchart TB
    World -.- Inlet1 === Junction1_In_2
    Junction1_In_2 === Junction1
    Junction1 === Junction1_Out
    Junction1_Out === CS1_A
    CS1_A --- CS1_B
    CS1_B === Junction1_In_1 
    Junction1_In_1 === Junction1

    World -.- Inlet2 === Junction2_In_1
    Junction2_In_1 === Junction2
    Junction2 === Junction2_Out
    Junction2_Out === CS2_A
    CS2_A --- CS2_B
    CS2_B === Junction2_In_2 
    Junction2_In_2 === Junction2
```
```mermaid
stateDiagram
    [*] --> Inlet1
    Inlet1 --> Junction1_In_2
    Junction1_In_2 --> Junction1
    Junction1 --> Junction1_Out
    Junction1_Out --> CS1_A
    CS1_A-->CS1_B
    CS1_B-->Junction1_In_1
    Junction1_In_1-->Junction1

    [*] --> Inlet2
    Inlet2 --> Junction2_In_1
    Junction2_In_1 --> Junction2
    Junction2 --> Junction2_Out
    Junction2_Out --> CS2_A
    CS2_A-->CS2_B
    CS2_B-->Junction2_In_2
    Junction2_In_2-->Junction2
```
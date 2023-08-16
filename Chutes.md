# Experiments
```mermaid
flowchart TB
    World -.- Inlet&nbspY
    Inlet&nbspY ---CS1_A---CS1_B--- Inlet&nbspX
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
    Inlet&nbspY ---CS1_A---CS1_B--- Outlet&nbspX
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
    Inlet&nbspY---CS1_A---CS1_B --- Junction_In_1-->Junction-->Junction_Out --- CS3_A---CS3_B---Outlet&nbspX
    Inlet&nbspX---CS2_A---CS2_B --- Junction_In_2-->Junction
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
    Junction_In_2 ==> Junction
    Junction ==> Junction_Out
    Junction_Out === Inlet&nbspY
    Junction_In_1 ==> Junction
    Inlet&nbspX ---CS1_A---CS1_B--- Junction_In_1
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
# Experiments
```mermaid
flowchart TB
    World -.- Inlet&nbspY
    Inlet&nbspY ---Inlet&nbspY_Out---Inlet&nbspX_Out--- Inlet&nbspX
    World -.- Inlet&nbspX
```
```mermaid
stateDiagram
    IY: Inlet&nbspY
    IX: Inlet&nbspX
    X1: Inlet&nbspX_Out
    X2: Inlet&nbspX_Out
    Y1: Inlet&nbspY_Out
    Y2: Inlet&nbspY_Out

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
    Inlet&nbspY ---Inlet&nbspY_Out---Inlet&nbspX_Out--- Outlet&nbspX
    World -.- Outlet&nbspX
```
```mermaid
stateDiagram
    IY: Inlet&nbspY
    OX: Outlet&nbspX
    X1: Outlet&nbspX_In
    Y1: Inlet&nbspY_Out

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
    Inlet&nbspY---Inlet&nbspY_Out --- Junction_In_1-->Junction-->Junction_Out --- Outlet&nbspX_In---Outlet&nbspX
    Inlet&nbspX---Inlet&nbspX_Out --- Junction_In_2-->Junction
    World -.- Inlet&nbspX
```
```mermaid
stateDiagram
    [*] --> Inlet&nbspY
    Inlet&nbspY --> Inlet&nbspY_Out
    Inlet&nbspY_Out --> Junction_In_1
    Junction_In_1 --> Junction
    Junction --> Junction_Out
    Junction_Out --> Outlet&nbspX_In
    Outlet&nbspX_In --> Outlet&nbspX
    Outlet&nbspX --> [*]
    [*] --> Inlet&nbspX
    Inlet&nbspX--> Inlet&nbspX_Out
    Inlet&nbspX_Out --> Junction_In_2
    Junction_In_2 --> Junction
```
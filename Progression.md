```mermaid
flowchart TB
  Electronics_Printer_MkII-->Tool_Printer_Mod
  Autolathe((Autolathe))-->Tool_Manufactory
  Alloys-.->Advanced_Furnace
  Advanced_Furnace-->Super_Alloys
  Autolathe-->Electronics_Printer
  Autolathe-->Arc_Furnace
  Arc_Furnace-->Ingots
  Ingots-.->Furnace
  Autolathe-->Furnace
  Furnace-->Alloys
  Furnace-->Ingots
  subgraph Tool_Manufactory
    Arc_Welder
  end
  Tool_Manufactory-.->Tool_Manufactory_MkII
  subgraph Tool_Manufactory_MkII
    Hardsuit
    Mining_Drill_Heavy\nMk_II_Arc_Welder
  end
  Super_Alloys-.->Battery_Cell_Nuclear
  Tool_Printer_Mod-.->Tool_Manufactory_MkII
  Autolathe-.->Autolathe_MkII
  Autolathe_Printer_Mod-.->Autolathe_MkII
  Autolathe-->Hydraulic_Pipe_Bender
  Pipe_Bender_Mod-.->Hydraulic_Pipe_Bender_MkII
  subgraph Hydraulic_Pipe_Bender_MkII
    Gas_Canister_Smart
  end
  Hydraulic_Pipe_Bender-.->Hydraulic_Pipe_Bender_MkII
  Electronics_Printer_Mod-.->Electronics_Printer_MkII
  subgraph Hydraulic_Pipe_Bender
    Active_Vent\nPassive_Vent
  end
  subgraph Electronics_Printer_MkII
    Advanced_Tablet\nLaptop
    Battery_Cell_Nuclear
    Advanced_Furnace
    Autolathe_Printer_Mod
    Pipe_Bender_Mod
    Tool_Printer_Mod
  end
  subgraph Electronics_Printer
    Electronics_Printer_Mod
    Battery_Cell_Large
    Integrated_Circuit_IC10
    IC_Editor_Motherboard\nComputer
  end
  Alloys-.->Battery_Cell_Large
  subgraph Autolathe_MkII
    Deep_Miner
  end
```
---
```mermaid
graph LR
  Tool_Manufactory-.->Tool_Manufactory_MkII
  Ingots-.->Furnace
  Alloys-.->Advanced_Furnace
  Alloys-.->Battery_Cell_Large
  Super_Alloys-.->Battery_Cell_Nuclear
  Super_Alloys-.->Hardsuit
  Tool_Printer_Mod-.->Tool_Manufactory_MkII
  Pipe_Bender_Mod-.->Hydraulic_Pipe_Bender_MkII
  Hydraulic_Pipe_Bender-.->Hydraulic_Pipe_Bender_MkII
  Electronics_Printer_Mod-.->Electronics_Printer_MkII
  Autolathe_Printer_Mod-.->Autolathe_MkII
  Autolathe-.->Autolathe_MkII
  Autolathe-->Hydraulic_Pipe_Bender
  Electronics_Printer_MkII-->Tool_Printer_Mod
  Autolathe((Autolathe))-->Tool_Manufactory
  Advanced_Furnace-->Super_Alloys
  Autolathe-->Electronics_Printer
  Autolathe-->Arc_Furnace
  Arc_Furnace-->Ingots
  Autolathe-->Furnace
  Furnace-->Alloys
  Furnace-->Ingots
  subgraph Tool_Manufactory
    Arc_Welder
  end
  subgraph Tool_Manufactory_MkII
    Hardsuit
    Mining_Drill_Heavy\nMk_II_Arc_Welder
  end
  subgraph Hydraulic_Pipe_Bender_MkII
    Gas_Canister_Smart
  end
  subgraph Hydraulic_Pipe_Bender
    Active_Vent\nPassive_Vent
  end
  subgraph Electronics_Printer_MkII
    Advanced_Tablet\nLaptop
    Battery_Cell_Nuclear
    Advanced_Furnace
    Autolathe_Printer_Mod
    Pipe_Bender_Mod
    Tool_Printer_Mod
  end
  subgraph Electronics_Printer
    Electronics_Printer_Mod
    Battery_Cell_Large
    Integrated_Circuit_IC10
    IC_Editor_Motherboard\nComputer
  end
  subgraph Autolathe_MkII
    Deep_Miner
  end
```
---
```mermaid
mindmap
  root((Lander))
    Autolathe
    Arc Furnace
      Ingots

```
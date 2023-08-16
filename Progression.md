```mermaid
graph TD;
Electronics_Printer_MkII-->Tool_Printer_Mod;
Autolathe-->Tool_Manufactory;
Alloys-->Advanced_Furnace;
Advanced_Furnace-->Super_Alloys;
Electronics_Printer-->Integrated_Circuit_IC10;
Electronics_Printer-->IC_Editor_Motherboard\nComputer;
Autolathe-->Electronics_Printer;
Autolathe-->Arc_Furnace;
Arc_Furnace-->Ingots;
Ingots-->Furnace;
Autolathe-->Furnace;
Furnace-->Alloys;
Tool_Manufactory-->Arc_Welder;
Tool_Manufactory-->Tool_Manufactory_MkII;
Tool_Manufactory_MkII-->Hardsuit;
Tool_Manufactory_MkII-->Mining_Drill_Heavy\nMk_II_Arc_Welder;
Tool_Printer_Mod-->Tool_Manufactory_MkII;
Electronics_Printer_MkII-->Advanced_Tablet\nLaptop;
Electronics_Printer_MkII-->Battery_Cell_Nuclear
Super_Alloys-->Battery_Cell_Nuclear;
Electronics_Printer_MkII-->Advanced_Furnace;
Electronics_Printer_MkII-->Autolathe_Printer_Mod;
Electronics_Printer_MkII-->Pipe_Bender_Mod;
Autolathe-->Autolathe_MkII;
Autolathe_Printer_Mod-->Autolathe_MkII;
Autolathe-->Hydraulic_Pipe_Bender;
Pipe_Bender_Mod-->Hydraulic_Pipe_Bender_MkII;
Hydraulic_Pipe_Bender_MkII-->Gas_Canister_Smart;
Hydraulic_Pipe_Bender-->Hydraulic_Pipe_Bender_MkII;
Hydraulic_Pipe_Bender-->Active_Vent\nPassive_Vent;
Electronics_Printer_Mod-->Electronics_Printer_MkII;
Electronics_Printer-->Electronics_Printer_Mod;
Electronics_Printer-->Battery_Cell_Large
Alloys-->Battery_Cell_Large;
Autolathe_MkII-->Deep_Miner;
```
```mermaid
mindmap
  root((mindmap))
    Origins
      Long history
      ::icon(mdi mdi-skull-outline)
      Popularisation
        British popular psychology author Tony Buzan
    Research
      On effectiveness<br/>and features
      On Automatic creation
        Uses
            Creative techniques
            Strategic planning
            Argument mapping
    Tools
      Pen and paper
      Mermaid
```
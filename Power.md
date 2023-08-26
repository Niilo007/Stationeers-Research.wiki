* [Home](../wiki)

# Experiments
----------------------------------------------------------------------------------------------------------------------------------

```mermaid
flowchart TB
    SB1["Station Battery 1 \nOn"] --> APC1[APC 1 \nOn] --> T1[Transformer 1 \nOn]
    T1 -- "2️⃣" --> L1[Light 1 \nOn]
    T1 == "1️⃣" ==> APC2[APC 2 \nOff \nHas Battery] --> T2[Transformer 2 \nOff] --> SB1
```

----------------------------------------------------------------------------------------------------------------------------------

```mermaid
flowchart TB
    SB1["Station Battery 1 \nOn"] --> T1[Transformer 1 \nOn]
    T1 -- "2️⃣" --> L1[Light 1 \nOn]
    APC1 == "1️⃣" ==> L3[Light 3 \nOn]
    T1 == "1️⃣" ==> T2[Transformer 2 \nOn] == "1️⃣" ==> L2[Light 2 \nOn]
    T1 == "1️⃣" ==> APC1[APC 1 \nOn] --> T3[Transformer 3 \nOff] -->SB1
```

----------------------------------------------------------------------------------------------------------------------------------

```mermaid
flowchart TB
    SB1["Station Battery 1 \nOn"] --> T1[Transformer 1 \nOn]
    T1 --"3️⃣"--> L1[Light 1 \nOn]
    APC1 --"2️⃣"--> L3[Light 3 \nOn]
    T1 == "1️⃣" ==> T2[Transformer 2 \nOn] --"2️⃣"--> L2[Light 2 \nOn]
    T2 == "1️⃣" ==> APC3[APC 3 \nOn] == "1️⃣" ==> L4[Light 4 \nOn]
    APC1 == "1️⃣" ==> APC2[APC 2 \nOn] == "1️⃣" ==> L5[Light 5 \nOn]
    T1 == "1️⃣" ==> APC1[APC 1 \nOn] --> T3[Transformer 3 \nOff] -->SB1
```

----------------------------------------------------------------------------------------------------------------------------------

```mermaid
flowchart TB
    SB1["Station Battery 1 \nOn"] --> T1[Transformer 1 \nOn]
    T1 --"3️⃣"--> L1[Light 1 \nOn]
    APC1 --"2️⃣"--> L3[Light 3 \nOn]
    T1 == "1️⃣" ==> T2[Transformer 2 \nOn] --"2️⃣"--> L2[Light 2 \nOn]
    T2 == "1️⃣" ==> APC3[APC 3 \nOn] == "1️⃣" ==> L4[Light 4 \nOn]
    APC1 == "1️⃣" ==> APC2[APC 2 \nOn] == "1️⃣" ==> L5[Light 5 \nOn]
    T1 == "1️⃣" ==> APC1[APC 1 \nOn \nHas Battery] --> T3[Transformer 3 \nOff] -->SB1
```

----------------------------------------------------------------------------------------------------------------------------------
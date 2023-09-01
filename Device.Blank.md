```mermaid
%%{init: {"flowchart": {"htmlLabels": true}} }%%
flowchart TD
    HyMa[Hydroponics Manager] --> Fa(Farmer)
    HyMa -.- 77(["- Monitoring of greenhouses
    - Choosing what to grow"])
    Fa  -.- 3(["- Planting
    - Harvesting"])
    PrMa --> FuOp[Furnace Operator] --> Mi(Miner) -.- 5(["- Mining"])
    FuOp -.- 54(["- Alloy smelting"])
    StCo[[Station Commander]] --> LeAr[[Lead Architect]] -.- 1(["- Base design"])
    LeAr --> Bu(Builder) 
    StCo --> ReAd[[Resource Administrator]]
    ReAd --> PrMa[[Production Manager]] --> HyMa
    TrMa[[Trade Manager]]
    ATF[Air Traffic Control] -.- 2(["- Managing landings and takeoffs"])
    ReAd --> TrMa --> ATF
    Engineer
    Programmer
    Researcher
    Doctor
```


-----------------------------

<html>
<body>
<!--StartFragment-->

Code | Appearing
-- | --
`${\color{red}Red}$` | ${\color{red}Red}$
`${\color{green}Green}$` | ${\color{green}Green}$
`${\color{lightgreen}Light \space Green}$` | ${\color{lightgreen}Light \space Green}$
`${\color{blue}Blue}$` | ${\color{blue}Blue}$
`${\color{lightblue}Light \space Blue}$` | ${\color{lightblue}Light \space Blue}$
`${\color{black}Black}$` | ${\color{black}Black}$
`${\color{white}White}$` | ${\color{white}White}$

<!--EndFragment-->
</body>
</html>

```diff
+ this text is highlighted in green
- this text is highlighted in red
```

```diff
- text in red
+ text in green
! text in orange
# text in gray
@@ text in purple (and bold)@@
```

![](/images/AC.png)
![](/images/Graphs/AC%20Operational.PNG)

[[/images/Icons/Can%20Interrogate.png|ALT TEXT]]

<img src="images/Icons/Can%20Interrogate.png">
<img src="images/AC.png">

| Device Logic Variables | Type | Min | Max | Read | Write |
| --- | --- | --- | --- | --- | --- |
| On | bool | 0 | 1 | ✔ | ✔ |
| Setting | float | -100 | 100 | ✔ | ❌ |
| Mode | int | 0 | 6 | ✔ | ✔ |

| Power Use | |
| --- | --- |
| Idle | 10W |
| Running | 100W |
| Min| 0W |
| Max| 200W |

[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Gas%20Sensor.png "Sensors")](https://github.com/Niilo007/Stationeers-Research/wiki/Sensors)


||||
|---|---|---|
|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Gas%20Sensor.png "Sensors")](https://github.com/Niilo007/Stationeers-Research/wiki/Sensors)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Cartridge.png "Cartridges")](https://github.com/Niilo007/Stationeers-Research/wiki/Cartridges)


[[images/AC.png|ALT TEXT]]
![AC](images/AC.png)



![https://github.com/Niilo007/Stationeers-Research/wiki/Sensors](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Gas%20Sensor.png)

![[https://github.com/Niilo007/Stationeers-Research/wiki/Sensors](https://github.com/Niilo007/Stationeers-Research/wiki/Sensors)](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Gas%20Sensor.png)

<table>
<tr>
<td>
Hi
</td>
</tr>
</table>

- [x] foo
  - [ ] bar
  - [x] baz
- [ ] bim

| f\|oo  |
| ------ |
| b `\|` az |
| b **\|** im |

| abc | defghi |
:-: | -----------:
bar | baz

| foo | bar |
| --- | --- |
| baz | bim |


| abc | def |
| --- | --- |
| bar | baz |
> bar

| abc | def |
| --- | --- |
| bar |
| bar | baz | boo |


```stl
solid cube_corner
  facet normal 0.0 -1.0 0.0
    outer loop
      vertex 0.0 0.0 0.0
      vertex 1.0 0.0 0.0
      vertex 0.0 0.0 1.0
    endloop
  endfacet
  facet normal 0.0 0.0 -1.0
    outer loop
      vertex 0.0 0.0 0.0
      vertex 0.0 1.0 0.0
      vertex 1.0 0.0 0.0
    endloop
  endfacet
  facet normal -1.0 0.0 0.0
    outer loop
      vertex 0.0 0.0 0.0
      vertex 0.0 0.0 1.0
      vertex 0.0 1.0 0.0
    endloop
  endfacet
  facet normal 0.577 0.577 0.577
    outer loop
      vertex 1.0 0.0 0.0
      vertex 0.0 1.0 0.0
      vertex 0.0 0.0 1.0
    endloop
  endfacet
endsolid
```

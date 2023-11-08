* [Home](../wiki)
* [Trading](../wiki/Trading)
  * [Trader Types](../wiki/Trading#trader-types)
    * [Green Futures](../wiki/Trading#green-futures)
* [Foods](../wiki/Foods)
* [Composters](../wiki/Composters#composters)
* [Hydroponics](../wiki/Hydroponics)
* [Plants](../wiki/Plants#plants)
  * [Potato](../wiki/Plants#potato)
  * [Corn](../wiki/Plants#corn)
  * [Tomato](../wiki/Plants#Tomato)
  * [Wheat](../wiki/Plants#Wheat)
  * [Soybean](../wiki/Plants#Soybean)
  * [Rice](../wiki/Plants#rice)
  * [Pumpkin](../wiki/Plants#Pumpkin)
  * [Mushroom](../wiki/Plants#Mushroom)
  * [Hay](../wiki/Plants#hay)
  * [Fern](../wiki/Plants#fern)
  * [Darga Fern](../wiki/Plants#darga-fern)

----------------------------------------------------------------------------------------------------------------------------------------

# Plants

* Requirements:
  * Plants need at least 1mol of liquid [water](../wiki/Gasses#water) in the pipe network to survive and grow.
  * A minimum of 1% [carbon dioxide](../wiki/Gasses#carbon-dioxide) in the atmosphere.
    * Some plants may require a different or multiple gasses. Like the [mushroom](#mushroom) or [soybean](#soybean).
  * Suitable temperature and pressure.
    * The exact requirements vary from plant to plant, and different genetics.
  * Sunlight.
    * Either from the sun, or a [grow light](../wiki/Hydroponics#structure-Grow-Light).
    * Plants also need some darkness, or they will die.
    * Some plants do not need any sunlight, like the [mushroom](#mushroom).
  * Darkness.
    * Plants need some time to rest every day.
      * This can be achieved by using the suns natural cycle, or [grow light](../wiki/Hydroponics#structure-Grow-Light)s controlled with a logic system. 

----------------------------------------------------------------------------------------------------------------------------------------

## Potato

> Potatoes are a simple, fast growing crop that can keep [Stationeers](../wiki/Factions#stationeers) alive in emergencies.

| Potato|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plant/ItemPotato.png)|| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Plant%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable | ❌ |
|Prefab Hash| 1929046963
|Prefab Name| ItemPotato
|______________ **Item** ______________| ____________| ____________
| Stack Size | 20 |
| [Class](../wiki/Item-Classes#item-classes) | [Plant](#plants) | 11 <!--✅Confirmed 7.9.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | [Resources]() | 3  <!--✅Confirmed 7.9.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature |  100℃ | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | 1200℃| <!-- 300℃  -->
|______________ **Food** ______________| ____________| ____________
| Nutrition                            | 10
|_____________ **Decay** _____________| ____________| ____________
| Decay Rate | 0.00018
|__________ **Plant / Seed** __________| ____________| ____________
| Growth Time                           | 40min 1s  |
| Can Be Planted                        | ✔
| Perennial                             | ❌
|____________ **Reagents** ____________ |____________| ____________
| [Potato](../wiki/Reagents#potato)| 1|
|___________ **Tradeable <sup>[?](../wiki/Trading)</sup>** ___________| ____________| ____________
| Buy Price                          | NA
| Sell Price                         | €3.00

| Gene                            | Abs. Min.  | Default                             | Abs. Max.      |      |
|:--------------------------------|:-----------|:-----------------------------------:|---------------:|:----:|
| Growth Temperature Range        | -30℃       | 0℃ - 20℃ - 30℃ - 50℃            | 80℃           | 🌡
| Growth Pressure Range           | 10kPa       | 25kPa - 51kPa - 100kPa - 200kPa    | 400kPa         | ↕
| Growth Speed Multiplier         | 75%         | 100%                               | 125%           | ⏱
| Light Per Day                   | 12min 30s   | 10min                              | 7min 30s       | ☀
| Darkness Per Day                | 6min 15s    | 3min 20s                           | 3min 45s       | 🌑
| Gas Production                  | 75%         | 100%                               | 125%           | 💨
| Water Usage                     | 75%         | 100%                               | 125%           | 💧
| Undesired Gas Resistance        | 0.75kPa     | 1kPa                               | 1.2kPa         | 🛡☢
| Time Until Drought Damage | $\text{\textcolor{SpringGreen}{22min 30s}}$| $\text{\textcolor{green}{30min}}$| $\text{\textcolor{green}{37min 30s}}$| ⏳🚱
| Time Until Toxin Damage | $\text{\textcolor{orange}{3min 45s}}$|$\text{\textcolor{SpringGreen}{5min}}$|$\text{\textcolor{green}{6min 15s}}$| ⏳☢
| Time Until Frozen Damage | $\text{\textcolor{orange}{3min 45s}}$|$\text{\textcolor{SpringGreen}{5min}}$|$\text{\textcolor{green}{6min 15s}}$ | ⏳❄
| Time Until Overheat Damage | $\text{\textcolor{orange}{3min 45s}}$|$\text{\textcolor{SpringGreen}{5min}}$|$\text{\textcolor{green}{6min 15s}}$| ⏳🔥
| Time Until Suffocate Damage | $\text{\textcolor{green}{45min}}$| $\text{\textcolor{green}{1h}}$    |$\text{\textcolor{green}{1h 15min}}$| ⏳💫
| Time Until Low Pressure Damage  | 7min 30s    | $\text{\textcolor{green}{10min}}$  | 12min 30s      | ⏳⏬
| Time Until High Pressure Damage | 7min 30s    | $\text{\textcolor{green}{10min}}$  | 12min 30s      | ⏳⏫
| Time Until Light Damage         | 45min       | $\text{\textcolor{green}{1h}}$     | 1h 15min       | ⏳☀
| Time Until Darkness Damage      | 45min       | $\text{\textcolor{green}{1h}}$     | 1h 15min       | ⏳🌑

|Growth Stages|Growth|Mature|Seeding|Yield|
|-|-----|------|-------|-----|
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Potato0.png)|0| 0 | -1
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Potato1.png)|1| 0 | -1
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Potato2.png)|2| 0 | -1
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Potato3.png)|3| 0 | -1
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Potato4.png)|4| 1 | -1 | 2x [Potato](#Potato)
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Potato5.png)|5| 1 | 1 |1x [Potato Seeds](#Potato-seeds)

----------------------------------------------------------------------------------------------------------------------------------------

### Potato Seeds

> Grow a [Potato](#Potato).

| Potato Seeds |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plant/SeedBag_Potato.png)|| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Plant%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable | ❌ |
|Prefab Hash| 1005571172
|Prefab Name| SeedBag_Potato
|______________ **Item** ______________| ____________| ____________
| Stack Size | 10 |
| [Class](../wiki/Item-Classes#item-classes) | [Plant](#plants) | 11 <!--✅Confirmed 7.9.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | [Food](../wiki/Foods) | 4 <!--✅Confirmed 7.9.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature |  100℃ | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃| <!-- 300℃  -->
|__________ **Plant / Seed** __________| ____________| ____________
| Growth Time                           | 40min 1s  |
| Can Be Planted                        | ✔
| Perennial                             | ❌
|___________ **Tradeable <sup>[?](../wiki/Trading)</sup>** ___________| ____________| ____________
| Buy Price                            | €16.66
| Sell Price                           | NA

----------------------------------------------------------------------------------------------------------------------------------------

## Corn

> A long growth time staple crop. Its low requirement for darkness allows for accelerated growing if provided with extra light.

| Corn|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plant/ItemCorn.png)|| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Plant%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌ |
| Prefab Hash | 258339687
| Prefab Name | ItemCorn
|______________ **Item** ______________| ____________| ____________
| Stack Size | 20 |
| [Class](../wiki/Item-Classes#item-classes) | [Plant](#plants) | 11 <!--✅Confirmed 7.9.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | [Resources]() | 3  <!--✅Confirmed 7.9.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature |  50℃ | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | 100℃| <!-- 300℃  -->
|______________ **Food** ______________| ____________| ____________
| Nutrition                            | 10
|_____________ **Decay** _____________| ____________| ____________
| Decay Rate | 0.0002
|__________ **Plant / Seed** __________| ____________| ____________
| Growth Time                           | 2h 0min 1s  |
| Can Be Planted                        | ✔
| Perennial                             | ❌ <!--✅Confirmed 2.9.2023✅-->
|____________ **Reagents** ____________ |____________| ____________
| [Corn](../wiki/Reagents#Corn)| 1|
|___________ **Tradeable <sup>[?](../wiki/Trading)</sup>** ___________| ____________| ____________
| Buy Price                          | NA
| Sell Price                         | €12.00

| Gene                            | Abs. Min.  | Default                             | Abs. Max.      |      |
|:--------------------------------|:-----------|:-----------------------------------:|---------------:|:----:|
| Growth Temperature Range        | -30℃       | 0℃ - 20℃ - 30℃ - 50℃            | 80℃           | 🌡
| Growth Pressure Range           | 10kPa       | 25kPa - 51kPa - 100kPa - 200kPa    | 400kPa         | ↕
| Growth Speed Multiplier         | 75%         | 100%                               | 125%           | ⏱
| Light Per Day                   | 10min 25s   | 8min 20s                           | 6min 15s       | ☀
| Darkness Per Day                | 4min 10s    | 3min 20s                           | 2min 30s       | 🌑
| Gas Production                  | 75%         | 100%                               | 125%           | 💨
| Water Usage                     | 75%         | 100%                               | 125%           | 💧
| Undesired Gas Resistance        | 0.75kPa     | 1kPa                               | 1.2kPa         | 🛡☢
| Time Until Drought Damage| $\text{\textcolor{SpringGreen}{22min 30s}}$| $\text{\textcolor{green}{30min}}$| $\text{\textcolor{green}{37min 30s}}$| ⏳🚱
| Time Until Toxin Damage | $\text{\textcolor{orange}{3min 45s}}$|$\text{\textcolor{SpringGreen}{5min}}$|$\text{\textcolor{green}{6min 15s}}$| ⏳☢
| Time Until Frozen Damage | $\text{\textcolor{orange}{3min 45s}}$|$\text{\textcolor{SpringGreen}{5min}}$|$\text{\textcolor{green}{6min 15s}}$ | ⏳❄
| Time Until Overheat Damage | $\text{\textcolor{orange}{3min 45s}}$|$\text{\textcolor{SpringGreen}{5min}}$|$\text{\textcolor{green}{6min 15s}}$| ⏳🔥
| Time Until Suffocate Damage | $\text{\textcolor{green}{45min}}$| $\text{\textcolor{green}{1h}}$    |$\text{\textcolor{green}{1h 15min}}$| ⏳💫
| Time Until Low Pressure Damage  | 7min 30s    | $\text{\textcolor{green}{10min}}$  | 12min 30s      | ⏳⏬
| Time Until High Pressure Damage | 7min 30s    | $\text{\textcolor{green}{10min}}$  | 12min 30s      | ⏳⏫
| Time Until Light Damage         | 45min       | $\text{\textcolor{green}{1h}}$     | 1h 15min       | ⏳☀
| Time Until Darkness Damage      | 45min       | $\text{\textcolor{green}{1h}}$     | 1h 15min       | ⏳🌑

|Growth Stages|Growth|Mature|Seeding|Yield|
|-|-----|------|-------|-----|
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Corn0.png)|0| 0 | -1
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Corn1.png)|1| 0 | -1
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Corn2.png)|2| 0 | -1
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Corn3.png)|3| 0 | -1
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Corn4.png)|4| 0 | -1
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Corn5.png)|5| 1 | -1 |3x [Corn](#Corn)
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Corn6.png)|6| 1 | 1 | 1x [Corn Seeds](#Corn-Seeds)

----------------------------------------------------------------------------------------------------------------------------------------

### Corn Seeds

> Grow a [Corn](#Corn).

| Corn Seeds |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plant/SeedBag_Corn.png)|| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Plant%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌ |
| Prefab Hash | -1290755415
| Prefab Name | SeedBag_Corn
|______________ **Item** ______________| ____________| ____________
| Stack Size | 10 |
| [Class](../wiki/Item-Classes#item-classes) | [Plant](#plants) | 11 <!--✅Confirmed 2.9.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | [Food](../wiki/Foods) | 4 <!--✅Confirmed 2.9.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature |  100℃ | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃| <!-- 300℃  -->
|__________ **Plant / Seed** __________| ____________| ____________
| Growth Time                           | 2h 0min 1s  |
| Can Be Planted                        | ✔
| Perennial                             | ❌ <!--✅Confirmed 2.9.2023✅-->
|___________ **Tradeable <sup>[?](../wiki/Trading)</sup>** ___________| ____________| ____________
| Buy Price                          | €100.00
| Sell Price                         | NA

----------------------------------------------------------------------------------------------------------------------------------------

## Tomato 

> Tomato plants are perennial, and will produce multiple harvests without needing to be replanted. Once the plant is mature, it will fruit at a moderate pace.

| Tomato |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plant/ItemTomato.png)|| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Plant%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌ |
| Prefab Hash | -998592080
| Prefab Name | ItemTomato
|______________ **Item** ______________| ____________| ____________
| Stack Size | 20 |
| [Class](../wiki/Item-Classes#item-classes) | [Plant](#plants) | 11 <!--✅Confirmed 7.9.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | [Resources]() | 3  <!--✅Confirmed 7.9.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature |  100℃ | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃| <!-- 300℃  -->
|______________ **Food** ______________| ____________| ____________
| Nutrition                            | 15
|_____________ **Decay** _____________| ____________| ____________
| Decay Rate | 0.0002
|__________ **Plant / Seed** __________| ____________| ____________
| Growth Time                           | 4h 0min 1s  |
| Can Be Planted                        | ✔
| Perennial                             | ✔ <!--✅Confirmed 2.9.2023✅-->
|____________ **Reagents** ____________ |____________| ____________
| [Tomato](../wiki/Reagents#Tomato)| 1|
|___________ **Tradeable <sup>[?](../wiki/Trading)</sup>** ___________| ____________| ____________
| Buy Price                          | NA
| Sell Price                         | €6.00

| Gene                            | Abs. Min.  | Default                             | Abs. Max.      |      |
|:--------------------------------|:-----------|:-----------------------------------:|---------------:|:----:|
| Growth Temperature Range        | -30℃       | 0℃ - 20℃ - 30℃ - 50℃            | 80℃           | 🌡
| Growth Pressure Range           | 10kPa       | 25kPa - 51kPa - 100kPa - 200kPa    | 400kPa         | ↕
| Growth Speed Multiplier         | 75%         | 100%                               | 125%           | ⏱
| Light Per Day                   | 10min       | 8min                               | 6min           | ☀
| Darkness Per Day                | 6min 15s    | 5min                               | 3min 45s       | 🌑
| Gas Production                  | 75%         | 100%                               | 125%           | 💨
| Water Usage                     | 75%         | 100%                               | 125%           | 💧
| Undesired Gas Resistance        | 0.75kPa     | 1kPa                               | 1.2kPa         | 🛡☢
| Time Until Drought Damage | $\text{\textcolor{orange}{15min}}$| $\text{\textcolor{orange}{20min}}$ | $\text{\textcolor{SpringGreen}{25min}}$  | ⏳🚱
| Time Until Toxin Damage | $\text{\textcolor{orange}{3min 45s}}$|$\text{\textcolor{SpringGreen}{5min}}$|$\text{\textcolor{green}{6min 15s}}$| ⏳☢
| Time Until Frozen Damage | $\text{\textcolor{red}{1min 30s}}$| $\text{\textcolor{red}{2min}}$| $\text{\textcolor{red}{2min 30s}}$| ⏳❄
| Time Until Overheat Damage  | $\text{\textcolor{red}{1min 30s}}$| $\text{\textcolor{red}{2min}}$| $\text{\textcolor{red}{2min 30s}}$| ⏳🔥
| Time Until Suffocate Damage | $\text{\textcolor{orange}{15min}}$ | $\text{\textcolor{orange}{20min}}$ | $\text{\textcolor{SpringGreen}{25min}}$ | ⏳💫
| Time Until Low Pressure Damage  | $\text{\textcolor{red}{1min 30s}}$| $\text{\textcolor{red}{2min}}$| $\text{\textcolor{red}{2min 30s}}$|⏳⏬
| Time Until High Pressure Damage | $\text{\textcolor{red}{1min 30s}}$| $\text{\textcolor{red}{2min}}$| $\text{\textcolor{red}{2min 30s}}$| ⏳⏫
| Time Until Light Damage         | 45min       | $\text{\textcolor{green}{1h}}$     | 1h 15min       | ⏳☀
| Time Until Darkness Damage      | 45min       | $\text{\textcolor{green}{1h}}$     | 1h 15min       | ⏳🌑

|Growth Stages|Growth|Mature|Seeding|Yield|
|-|-----|------|-------|-----|
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Tomato0.png)|0| 0 | -1
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Tomato1.png)|1| 0 | -1
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Tomato2.png)|2| 0 | -1
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Tomato3.png)|3| 0 | -1
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Tomato4.png)|4| 0 | -1
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Tomato5.png)|5| 1 | -1 |3x [Tomato](#tomato)
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Tomato6.png)|6| 1 | 1 | 1x [Tomato Seeds](#Tomato-Seeds)

----------------------------------------------------------------------------------------------------------------------------------------

### Tomato Seeds

> Grow a [Tomato](#Tomato).

| Tomato Seeds |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plant/SeedBag_Tomato.png)|| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Plant%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌ |
| Prefab Hash | -1922066841
| Prefab Name | SeedBag_Tomato
|______________ **Item** ______________| ____________| ____________
| Stack Size | 10 |
| [Class](../wiki/Item-Classes#item-classes) | [Plant](#plants) | 11 <!--✅Confirmed 2.9.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | [Food](../wiki/Foods) | 4 <!--✅Confirmed 2.9.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature |  100℃ | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃| <!-- 300℃  -->
|__________ **Plant / Seed** __________| ____________| ____________
| Growth Time                           | 4h 0min 1s  |
| Can Be Planted                        | ✔
| Perennial                             | ✔ <!--✅Confirmed 2.9.2023✅-->
|___________ **Tradeable <sup>[?](../wiki/Trading)</sup>** ___________| ____________| ____________
| Buy Price                            | €16.66
| Sell Price                           | NA

----------------------------------------------------------------------------------------------------------------------------------------

## Wheat 

> A classical symbol of growth and new life, wheat takes a moderate time to grow. Its main use is to create [flour](../wiki/Foods#flour) using the [Reagent Processor](../wiki/Appliances#reagent-processor).

| Wheat |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plant/ItemWheat.png)|| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Plant%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌ |
| Prefab Hash | -1057658015
| Prefab Name | ItemWheat
|______________ **Item** ______________| ____________| ____________
| Stack Size | 100 |
| [Class](../wiki/Item-Classes#item-classes) | [Plant](#plants) | 11 <!--✅Confirmed 7.9.2023✅--><!--✅Confirmed 7.9.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default[*](https://github.com/Niilo007/Stationeers-Research/issues/52) | 0
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature |  100℃ | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | 1200℃| <!-- 300℃  -->
|______________ **Food** ______________| ____________| ____________
| Nutrition                            | 5
|_____________ **Decay** _____________| ____________| ____________
| Decay Rate | 0.00005
|__________ **Plant / Seed** __________| ____________| ____________
| Growth Time                           | 1h 0min 1s  |
| Can Be Planted                        | ✔
| Perennial                             | ❌ <!--✅Confirmed 7.9.2023✅-->
|____________ **Reagents** ____________ |____________| ____________
| [Wheat](../wiki/Reagents#Wheat)| 1|
|___________ **Tradeable <sup>[?](../wiki/Trading)</sup>** ___________| ____________| ____________
| Buy Price                          | NA
| Sell Price                         | €6.00

| Gene                            | Abs. Min.  | Default                             | Abs. Max.      |      |
|:--------------------------------|:-----------|:-----------------------------------:|---------------:|:----:|
| Growth Temperature Range        | -30℃       | 0℃ - 20℃ - 30℃ - 50℃            | 80℃           | 🌡
| Growth Pressure Range           | 10kPa       | 25kPa - 51kPa - 100kPa - 200kPa    | 400kPa         | ↕
| Growth Speed Multiplier         | 75%         | 100%                               | 125%           | ⏱
| Light Per Day                   | 12min 30s   | 10min                              | 7min 30s       | ☀
| Darkness Per Day                | 6min 15s    | 5min                               | 3min 45s       | 🌑
| Gas Production                  | 75%         | 100%                               | 125%           | 💨
| Water Usage                     | 75%         | 100%                               | 125%           | 💧
| Undesired Gas Resistance        | 0.75kPa     | 1kPa                               | 1.2kPa         | 🛡☢
| Time Until Drought Damage   | $\text{\textcolor{SpringGreen}{22min 30s}}$|$\text{\textcolor{green}{30min}}$|$\text{\textcolor{green}{37min 30s}}$|⏳🚱
| Time Until Toxin Damage     | $\text{\textcolor{orange}{3min 45s}}$|$\text{\textcolor{SpringGreen}{5min}}$ |$\text{\textcolor{green}{6min 15s}}$|⏳☢
| Time Until Frozen Damage    | $\text{\textcolor{orange}{3min 45s}}$|$\text{\textcolor{SpringGreen}{5min}}$ |$\text{\textcolor{green}{6min 15s}}$ |⏳❄
| Time Until Overheat Damage  | $\text{\textcolor{orange}{3min 45s}}$|$\text{\textcolor{SpringGreen}{5min}}$ |$\text{\textcolor{green}{6min 15s}}$|⏳🔥
| Time Until Suffocate Damage | $\text{\textcolor{green}{45min}}$    | $\text{\textcolor{green}{1h}}$        |$\text{\textcolor{green}{1h 15min}}$|⏳💫
| Time Until Low Pressure Damage  | 7min 30s    | $\text{\textcolor{green}{10min}}$  | 12min 30s      | ⏳⏬
| Time Until High Pressure Damage | 7min 30s    | $\text{\textcolor{green}{10min}}$  | 12min 30s      | ⏳⏫
| Time Until Light Damage         | 45min       | $\text{\textcolor{green}{1h}}$     | 1h 15min       | ⏳☀
| Time Until Darkness Damage      | 45min       | $\text{\textcolor{green}{1h}}$     | 1h 15min       | ⏳🌑

|Growth Stages|Growth|Mature|Seeding|Yield|
|-|-----|------|-------|-----|
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Wheat0.png)|0| 0 | -1
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Wheat1.png)|1| 0 | -1
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Wheat2.png)|2| 0 | -1
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Wheat3.png)|3| 0 | -1
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Wheat4.png)|4| 1 | -1 | 3x [Wheat](#wheat) 
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Wheat5.png)|5| 1 | 1 | 1x [Wheat Seeds](#Wheat-Seeds)

----------------------------------------------------------------------------------------------------------------------------------------

### Wheat Seeds

> Grow some [Wheat](#wheat).

| Wheat Seeds |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plant/SeedBag_Wheet.png)|| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Plant%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌ |
| Prefab Hash | -654756733
| Prefab Name | SeedBag_Wheet
|______________ **Item** ______________| ____________| ____________
| Stack Size | 10 |
| [Class](../wiki/Item-Classes#item-classes) | [Plant](#plants) | 11 <!--✅Confirmed 2.9.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | [Food](../wiki/Foods) | 4 <!--✅Confirmed 2.9.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature |  100℃ | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃| <!-- 300℃  -->
|__________ **Plant / Seed** __________| ____________| ____________
| Growth Time                           | 1h 0min 1s  |
| Can Be Planted                        | ✔
| Perennial                             | ❌ <!--✅Confirmed 7.9.2023✅-->
|___________ **Tradeable <sup>[?](../wiki/Trading)</sup>** ___________| ____________| ____________
| Buy Price                            | €16.66
| Sell Price                           | NA

----------------------------------------------------------------------------------------------------------------------------------------

## Soybean 

> Soybeans grow at a moderate rate, but require atmospheric [Nitrogen](../wiki/Gasses#nitrogen) to grow. Its main use is to create [Soy Oil](../wiki/Foods#soy-oil).

| Soybean |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plant/ItemSoybean.png)|| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Plant%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable | ❌ |
| Prefab Hash| 1924673028
| Prefab Name| ItemSoybean
|______________ **Item** ______________| ____________| ____________
| Stack Size | 100 |
| [Class](../wiki/Item-Classes#item-classes) | [Plant](#plants) | 11 <!--✅Confirmed 7.9.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | [Resources]() | 3  <!--✅Confirmed 7.9.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature |  100℃ | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃| <!-- 300℃  -->
|______________ **Food** ______________| ____________| ____________
| Nutrition                            | 5
|_____________ **Decay** _____________| ____________| ____________
| Decay Rate | 0.00018
|__________ **Plant / Seed** __________| ____________| ____________
| Growth Time                           | 1h 0min 1s  |
| Can Be Planted                        | ✔
| Perennial                             | ❌ <!--✅Confirmed 7.9.2023✅-->
|____________ **Reagents** ____________ |____________| ____________
| [Soy](../wiki/Reagents#Soy)| 1|
|___________ **Tradeable <sup>[?](../wiki/Trading)</sup>** ___________| ____________| ____________
| Buy Price                          | NA
| Sell Price                         | €6.00

| Gene                            | Abs. Min.  | Default                             | Abs. Max.      |      |
|:--------------------------------|:-----------|:-----------------------------------:|---------------:|:----:|
| Growth Temperature Range        | -30℃       | 0℃ - 20℃ - 30℃ - 50℃            | 80℃           | 🌡
| Growth Pressure Range           | 10kPa       | 25kPa - 51kPa - 100kPa - 200kPa    | 400kPa         | ↕
| Growth Speed Multiplier         | 75%         | 100%                               | 125%           | ⏱
| Light Per Day                   | 12min 30s   | 10min                              | 7min 30s       | ☀
| Darkness Per Day                | 6min 15s    | 5min                               | 3min 45s       | 🌑
| Gas Production                  | 75%         | 100%                               | 125%           | 💨
| Water Usage                     | 75%         | 100%                               | 125%           | 💧
| Undesired Gas Resistance        | 0.75kPa     | 1kPa                               | 1.2kPa         | 🛡☢
| Time Until Drought Damage   | $\text{\textcolor{SpringGreen}{22min 30s}}$|$\text{\textcolor{green}{30min}}$|$\text{\textcolor{green}{37min 30s}}$|⏳🚱
| Time Until Toxin Damage     | $\text{\textcolor{orange}{3min 45s}}$|$\text{\textcolor{SpringGreen}{5min}}$ |$\text{\textcolor{green}{6min 15s}}$ |⏳☢
| Time Until Frozen Damage    | $\text{\textcolor{orange}{3min 45s}}$|$\text{\textcolor{SpringGreen}{5min}}$ |$\text{\textcolor{green}{6min 15s}}$ |⏳❄
| Time Until Overheat Damage  | $\text{\textcolor{orange}{3min 45s}}$|$\text{\textcolor{SpringGreen}{5min}}$ |$\text{\textcolor{green}{6min 15s}}$ |⏳🔥
| Time Until Suffocate Damage | $\text{\textcolor{green}{45min}}$    | $\text{\textcolor{green}{1h}}$        |$\text{\textcolor{green}{1h 15min}}$ |⏳💫
| Time Until Low Pressure Damage  | 7min 30s    | $\text{\textcolor{green}{10min}}$  | 12min 30s      | ⏳⏬
| Time Until High Pressure Damage | 7min 30s    | $\text{\textcolor{green}{10min}}$  | 12min 30s      | ⏳⏫
| Time Until Light Damage         | 45min       | $\text{\textcolor{green}{1h}}$     | 1h 15min       | ⏳☀
| Time Until Darkness Damage      | 45min       | $\text{\textcolor{green}{1h}}$     | 1h 15min       | ⏳🌑

|Growth Stages|Growth|Mature|Seeding|Yield|
|-|-----|------|-------|-----|
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Soy0.png)|0| 0 | -1
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Soy1.png)|1| 0 | -1
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Soy2.png)|2| 0 | -1
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Soy3.png)|3| 0 | -1
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Soy4.png)|4| 1 | -1 | 3x [Soybean](#Soybean)
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Soy5.png)|5| 1 | 1 | 1x [Soybean Seeds](#Soybean-Seeds)

----------------------------------------------------------------------------------------------------------------------------------------

### Soybean Seeds

> Grow some [Soybean](#Soybean).

| Soybean Seeds |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plant/SeedBag_Soybean.png)|| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Plant%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable | ❌ |
|Prefab Hash| 1783004244
|Prefab Name| SeedBag_Soybean
|______________ **Item** ______________| ____________| ____________
| Stack Size | 10 |
| [Class](../wiki/Item-Classes#item-classes) | [Plant](#plants) | 11 <!--✅Confirmed 7.9.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | [Food](../wiki/Foods) | 4 <!--✅Confirmed 7.9.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature |  100℃ | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃| <!-- 300℃  -->
|__________ **Plant / Seed** __________| ____________| ____________
| Growth Time                           | 1h 0min 1s  |
| Can Be Planted                        | ✔
| Perennial                             | ❌ <!--✅Confirmed 7.9.2023✅-->
|___________ **Tradeable <sup>[?](../wiki/Trading)</sup>** ___________| ____________| ____________
| Buy Price                            | €66.66
| Sell Price                           | NA

----------------------------------------------------------------------------------------------------------------------------------------

## Rice 

> Rice grows at a moderate rate as long as its supplied with plenty of water. Being more dependant on [water](../wiki/Gasses#water), rice plants can easily die during periods of drought.

| Rice |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plant/ItemRice.png)|| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Plant%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable | ❌ |
| Prefab Hash| 658916791
| Prefab Name| ItemRice
|______________ **Item** ______________| ____________| ____________
| Stack Size | 50 |
| [Class](../wiki/Item-Classes#item-classes) | [Plant](#plants) | 11 <!--✅Confirmed 7.9.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | [Resources]() | 3  <!--✅Confirmed 7.9.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature |  100℃ | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃| <!-- 300℃  -->
|______________ **Food** ______________| ____________| ____________
| Nutrition                            | 3
|_____________ **Decay** _____________| ____________| ____________
| Decay Rate                         | 0.0001
|__________ **Plant / Seed** __________| ____________| ____________
| Growth Time                           | 1h 0min 1s  |
| Can Be Planted                        | ✔
| Perennial                             | ❌ <!--✅Confirmed 7.9.2023✅-->
|____________ **Reagents** ____________ |____________| ____________
| [Rice](../wiki/Reagents#Rice)| 1g |
|___________ **Tradeable <sup>[?](../wiki/Trading)</sup>** ___________| ____________| ____________
| Buy Price                          | NA
| Sell Price                         | €6.00

| Gene                            | Abs. Min.  | Default                            | Abs. Max.      |      |
|:--------------------------------|:-----------|:----------------------------------:|---------------:|:----:|
| Growth Temperature Range        | -30℃       | 0℃ - 20℃ - 30℃ - 50℃           | 80℃           | 🌡
| Growth Pressure Range           | 10kPa       | 25kPa - 51kPa - 100kPa - 200kPa   | 400kPa         | ↕
| Growth Speed Multiplier         | 75%         | 100%                              | 125%           | ⏱
| Light Per Day                   | 12min 30s   | 10min                             | 7min 30s       | ☀
| Darkness Per Day                | 6min 15s    | 5min                              | 3min 45s       | 🌑
| Gas Production                  | 75%         | 100%                              | 125%           | 💨
| Water Usage                     | 75%         | 100%                              | 125%           | 💧
| Undesired Gas Resistance        | 0.75kPa     | 1kPa                              | 1.2kPa         | 🛡☢
| Time Until Drought Damage       | $\text{\textcolor{red}{3min 45s}}$ | $\text{\textcolor{red}{5min}}$ | $\text{\textcolor{red}{6min 15s}}$ | ⏳🚱
| Time Until Toxin Damage | $\text{\textcolor{orange}{3min 45s}}$|$\text{\textcolor{SpringGreen}{5min}}$|$\text{\textcolor{green}{6min 15s}}$| ⏳☢
| Time Until Frozen Damage | $\text{\textcolor{orange}{3min 45s}}$|$\text{\textcolor{SpringGreen}{5min}}$|$\text{\textcolor{green}{6min 15s}}$ | ⏳❄
| Time Until Overheat Damage | $\text{\textcolor{orange}{3min 45s}}$|$\text{\textcolor{SpringGreen}{5min}}$|$\text{\textcolor{green}{6min 15s}}$| ⏳🔥
| Time Until Suffocate Damage | $\text{\textcolor{green}{45min}}$| $\text{\textcolor{green}{1h}}$    |$\text{\textcolor{green}{1h 15min}}$| ⏳💫
| Time Until Low Pressure Damage  | 7min 30s    | $\text{\textcolor{green}{10min}}$ | 12min 30s      | ⏳⏬
| Time Until High Pressure Damage | 7min 30s    | $\text{\textcolor{green}{10min}}$ | 12min 30s      | ⏳⏫
| Time Until Light Damage         | 45min       | $\text{\textcolor{green}{1h}}$    | 1h 15min       | ⏳☀
| Time Until Darkness Damage      | 45min       | $\text{\textcolor{green}{1h}}$    | 1h 15min       | ⏳🌑

|Growth Stages|Growth|Mature|Seeding|Yield|
|-|-----|------|-------|-----|
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Rice0.png)|0| 0 | -1
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Rice1.png)|1| 0 | -1
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Rice2.png)|2| 0 | -1
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Rice3.png)|3| 0 | -1
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Rice4.png)|4| 1 | -1 | 3x [Rice](#rice)
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Rice5.png)|5| 1 | 1 | 1x [Rice Seeds](#Rice-Seeds)

----------------------------------------------------------------------------------------------------------------------------------------

### Rice Seeds

> Grow some [Rice](#Rice).

| Rice Seeds |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plant/SeedBag_Rice.png)|| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Plant%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable | ❌ |
|Prefab Hash| -1691151239
|Prefab Name| SeedBag_Rice
|______________ **Item** ______________| ____________| ____________
| Stack Size | 10 |
| [Class](../wiki/Item-Classes#item-classes) | [Plant](#plants) | 11 <!--✅Confirmed 2.9.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | [Food](../wiki/Foods) | 4 <!--✅Confirmed 2.9.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature |  100℃ | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃| <!-- 300℃  -->
|__________ **Plant / Seed** __________| ____________| ____________
| Growth Time                           | 1h 0min 1s  |
| Can Be Planted                        | ✔
| Perennial                             | ❌ <!--✅Confirmed 7.9.2023✅-->
|___________ **Tradeable <sup>[?](../wiki/Trading)</sup>** ___________| ____________| ____________
| Buy Price                            | €66.66
| Sell Price                           | NA

----------------------------------------------------------------------------------------------------------------------------------------

## Pumpkin

> Pumpkins are a perennial plant, with both a long growth time, and a long time between harvests. Its low requirement for darkness allows for accelerated growing if provided with extra light.

| Pumpkin|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plant/ItemPumpkin.png)|| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Plant%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable | ❌ |
|Prefab Hash| 1277828144
|Prefab Name| ItemPumpkin
|______________ **Item** ______________| ____________| ____________
| Stack Size | 20 |
| [Class](../wiki/Item-Classes#item-classes) | [Plant](#plants) | 11 <!--✅Confirmed 7.9.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | [Resources]() | 3  <!--✅Confirmed 7.9.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature |  100℃ | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃| <!-- 300℃  -->
|______________ **Food** ______________| ____________| ____________
| Nutrition                            | 50
|_____________ **Decay** _____________| ____________| ____________
| Decay Rate                          | 0.00018
|__________ **Plant / Seed** __________| ____________| ____________
| Growth Time                           | 4h 0min 1s  |
| Can Be Planted                        | ✔  <!--✅Confirmed 7.9.2023✅-->
| Perennial                             | ✔ <!--✅Confirmed 2.9.2023✅-->
|____________ **Reagents** ____________ |____________| ____________
| [Pumpkin](../wiki/Reagents#Pumpkin)| 1|
|___________ **Tradeable <sup>[?](../wiki/Trading)</sup>** ___________| ____________| ____________
| Buy Price                          | NA
| Sell Price                         | €12.00

| Gene                            | Abs. Min.  | Default                             | Abs. Max.      |      |
|:--------------------------------|:-----------|:-----------------------------------:|---------------:|:----:|
| Growth Temperature Range        | -30℃       | 0℃ - 20℃ - 30℃ - 50℃            | 80℃           | 🌡
| Growth Pressure Range           | 10kPa       | 25kPa - 51kPa - 100kPa - 200kPa    | 400kPa         | ↕
| Growth Speed Multiplier         | 75%         | 100%                               | 125%           | ⏱
| Light Per Day                   | 10min 25s   | 8min 20s                           | 6min 15s       | ☀
| Darkness Per Day                | 2min 5s     | 1min 40s                           | 1min 15s       | 🌑
| Gas Production                  | 75%         | 100%                               | 125%           | 💨
| Water Usage                     | 75%         | 100%                               | 125%           | 💧
| Undesired Gas Resistance        | 0.75kPa     | 1kPa                               | 1.2kPa         | 🛡☢
| Time Until Drought Damage   | $\text{\textcolor{SpringGreen}{22min 30s}}$|$\text{\textcolor{green}{30min}}$|$\text{\textcolor{green}{37min 30s}}$|⏳🚱
| Time Until Toxin Damage     | $\text{\textcolor{orange}{3min 45s}}$|$\text{\textcolor{SpringGreen}{5min}}$ |$\text{\textcolor{green}{6min 15s}}$ |⏳☢
| Time Until Frozen Damage    | $\text{\textcolor{orange}{3min 45s}}$|$\text{\textcolor{SpringGreen}{5min}}$ |$\text{\textcolor{green}{6min 15s}}$ |⏳❄
| Time Until Overheat Damage  | $\text{\textcolor{orange}{3min 45s}}$|$\text{\textcolor{SpringGreen}{5min}}$ |$\text{\textcolor{green}{6min 15s}}$ |⏳🔥
| Time Until Suffocate Damage | $\text{\textcolor{green}{45min}}$    | $\text{\textcolor{green}{1h}}$        |$\text{\textcolor{green}{1h 15min}}$ |⏳💫
| Time Until Low Pressure Damage  | 7min 30s    | $\text{\textcolor{green}{10min}}$  | 12min 30s      | ⏳⏬
| Time Until High Pressure Damage | 7min 30s    | $\text{\textcolor{green}{10min}}$  | 12min 30s      | ⏳⏫
| Time Until Light Damage         | 45min       | $\text{\textcolor{green}{1h}}$     | 1h 15min       | ⏳☀
| Time Until Darkness Damage      | 45min       | $\text{\textcolor{green}{1h}}$     | 1h 15min       | ⏳🌑

|Growth Stages|Growth|Mature|Seeding|Yield|
|-|-----|------|-------|-----|
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Pumpkin0.png)|0| 0 | -1
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Pumpkin1.png)|1| 0 | -1
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Pumpkin2.png)|2| 0 | -1
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Pumpkin3.png)|3| 0 | -1
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Pumpkin4.png)|4| 0 | -1
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Pumpkin5.png)|5| 1 | -1 |3x [Pumpkin](#Pumpkin)
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Pumpkin5.png)|6| 1 | 1 | 1x [Pumpkin Seeds](#Pumpkin-seeds)

----------------------------------------------------------------------------------------------------------------------------------------

### Pumpkin Seeds

> Grow a [Pumpkin](#Pumpkin).

| Pumpkin Seeds |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plant/SeedBag_Pumpkin.png)|| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Plant%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable | ❌ |
|Prefab Hash| 1423199840
|Prefab Name| SeedBag_Pumpkin
|______________ **Item** ______________| ____________| ____________
| Stack Size | 10 |
| [Class](../wiki/Item-Classes#item-classes) | [Plant](#plants) | 11 <!--✅Confirmed 7.9.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | [Food](../wiki/Foods) | 4 <!--✅Confirmed 7.9.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature |  100℃ | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃| <!-- 300℃  -->
|__________ **Plant / Seed** __________| ____________| ____________
| Growth Time                           | 4h 0min 1s  |
| Can Be Planted                        | ✔
| Perennial                             | ✔ <!--✅Confirmed 2.9.2023✅-->
|___________ **Tradeable <sup>[?](../wiki/Trading)</sup>** ___________| ____________| ____________
| Buy Price                            | €133.33
| Sell Price                           | NA

----------------------------------------------------------------------------------------------------------------------------------------

## Mushroom 

> A tasty food item. Unlike normal plants, it consumes [Oxygen](../wiki/Gasses#oxygen) and outputs [CarbonDioxide](../wiki/Gasses#Carbon-Dioxide). Mushrooms will only mature at a moderate rate in darkness, and prolonged light will kill it.

* [](.)<details><summary>Observations:</summary>   
  * Growth stage 0 - if conditions not met, will consume oxygen, but not release CO₂
  * Growth stage 0 - Not growing, but conditions good enough to emit CO₂
  * Growth stage 1 - Conditions good enough to grow

| Mushroom |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plant/ItemMushroom.png)|| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Plant%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable | ❌ |
| Prefab Hash| 2044798572
| Prefab Name| ItemMushroom
|______________ **Item** ______________| ____________| ____________
| Stack Size | 20 |
| [Class](../wiki/Item-Classes#item-classes) | [Plant](#plants) | 11 <!--✅Confirmed 7.9.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | [Resources]() | 3  <!--✅Confirmed 7.9.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature |  100℃ | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃| <!-- 300℃  -->
|______________ **Food** ______________| ____________| ____________
| Nutrition                            | 10
|_____________ **Decay** _____________| ____________| ____________
| Decay Rate                          | 0.0002
|__________ **Plant / Seed** __________| ____________| ____________
| Growth Time                           | 1h 0min 1s  |
| Can Be Planted                        | ✔
| Perennial                             | ❌ <!--✅Confirmed 7.9.2023✅-->
|___________ **Tradeable <sup>[?](../wiki/Trading)</sup>** ___________| ____________| ____________
| Buy Price                          | NA
| Sell Price                         | €8.00

| Gene                            | Abs. Min.  | Default                             | Abs. Max.      |      |
|:--------------------------------|:-----------|:-----------------------------------:|---------------:|:----:|
| Growth Temperature Range        | -30℃       | 0℃ - 20℃ - 30℃ - 50℃            | 80℃           | 🌡
| Growth Pressure Range           | 10kPa       | 25kPa - 51kPa - 100kPa - 200kPa    | 400kPa         | ↕
| Growth Speed Multiplier         | 75%         | 100%                               | 125%           | ⏱
| Light Per Day                   | 0s          | 0s                                 | 0s             | ☀
| Darkness Per Day                | 22min 55s   | 18min 20s                          | 13min 30s      | 🌑
| Gas Production                  | 75%         | 100%                               | 125%           | 💨
| Water Usage                     | 75%         | 100%                               | 125%           | 💧
| Undesired Gas Resistance        | 0.75kPa     | 1kPa                               | 1.2kPa         | 🛡☢
| Time Until Drought Damage | $\text{\textcolor{SpringGreen}{22min 30s}}$|$\text{\textcolor{green}{30min}}$| $\text{\textcolor{green}{37min 30s}}$ | ⏳🚱
| Time Until Toxin Damage | $\text{\textcolor{orange}{3min 45s}}$|$\text{\textcolor{SpringGreen}{5min}}$|$\text{\textcolor{green}{6min 15s}}$| ⏳☢
| Time Until Frozen Damage | $\text{\textcolor{orange}{3min 45s}}$|$\text{\textcolor{SpringGreen}{5min}}$|$\text{\textcolor{green}{6min 15s}}$ | ⏳❄
| Time Until Overheat Damage | $\text{\textcolor{orange}{3min 45s}}$|$\text{\textcolor{SpringGreen}{5min}}$|$\text{\textcolor{green}{6min 15s}}$| ⏳🔥
| Time Until Suffocate Damage | $\text{\textcolor{red}{3min 45s}}$| $\text{\textcolor{red}{5min}}$ | $\text{\textcolor{red}{6min 15s}}$| ⏳💫
| Time Until Low Pressure Damage  | 7min 30s    | $\text{\textcolor{green}{10min}}$  | 12min 30s      | ⏳⏬
| Time Until High Pressure Damage | 7min 30s    | $\text{\textcolor{green}{10min}}$  | 12min 30s      | ⏳⏫
| Time Until Light Damage         | 1min 30s    | $\text{\textcolor{red}{2min}}$     | 2min 30s       | ⏳☀
| Time Until Darkness Damage      | 1min 30s    | $\text{\textcolor{red}{2min}}$     | 2min 30s       | ⏳🌑

|Growth Stages|Growth|Mature|Seeding|Yield|
|-|-----|------|-------|-----|
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Mushroom0.png)|0| 0 | -1
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Mushroom1.png)|1| 0 | -1
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Mushroom2.png)|2| 0 | -1
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Mushroom3.png)|3| 0 | -1
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Mushroom4.png)|4| 1 | -1 | 3x [Mushroom](#Mushroom)
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Mushroom4.png)|5| 1 | 1 | 1x [Mushroom Seeds](#Mushroom-Seeds)

----------------------------------------------------------------------------------------------------------------------------------------

### Mushroom Seeds

> Grow a [Mushroom](#Mushroom).

| Mushroom Seeds |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plant/SeedBag_Mushroom.png)|| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Plant%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable | ❌ |
|Prefab Hash| 311593418
|Prefab Name| SeedBag_Mushroom
|______________ **Item** ______________| ____________| ____________
| Stack Size | 10 |
| [Class](../wiki/Item-Classes#item-classes) | [Plant](#plants) | 11 <!--✅Confirmed 2.9.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | [Food](../wiki/Foods) | 4 <!--✅Confirmed 2.9.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature |  100℃ | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃| <!-- 300℃  -->
|__________ **Plant / Seed** __________| ____________| ____________
| Growth Time                           | 1h 0min 1s  |
| Can Be Planted                        | ✔
| Perennial                             | ❌ <!--✅Confirmed 7.9.2023✅-->
|___________ **Tradeable <sup>[?](../wiki/Trading)</sup>** ___________| ____________| ____________
| Buy Price                          | €100.00
| Sell Price                         | NA

----------------------------------------------------------------------------------------------------------------------------------------

## Hay

| Hay |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plant/ItemCropHay.png)|| 
|____________ **General** ____________| ____________| ____________
| Paintable | ❌ |
|Prefab Hash| 215486157
|Prefab Name| ItemCropHay
|______________ **Item** ______________| ____________| ____________
| Stack Size | 100 |
| [Class](../wiki/Item-Classes#item-classes) | None | 0 <!--✅Confirmed 7.9.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default[*](https://github.com/Niilo007/Stationeers-Research/issues/52) | 0  <!--✅Confirmed 7.9.2023✅-->
|_____________ **Decay** _____________| ____________| ____________
| Decay Rate                          | 0.00018
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature |   | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | | <!-- 300℃  -->

----------------------------------------------------------------------------------------------------------------------------------------

### Switch Grass 

| Switch Grass |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plant/ItemPlantSwitchGrass.png)|| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Plant%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable | ❌ |
|Prefab Hash| -532672323
|Prefab Name| ItemPlantSwitchGrass
|______________ **Item** ______________| ____________| ____________
| Stack Size | |
| [Class](../wiki/Item-Classes#item-classes) |  | 
| [SortingClass](../wiki/Item-Classes#sorting-classes) || 
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature |   | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | | <!-- 300℃  -->
|__________ **Plant / Seed** __________| ____________| ____________
| Growth Time                           | 1h 0min 1s  |
| Can Be Planted                        | ✔
| Perennial                             | ✔ <!--✅Confirmed 7.9.2023✅-->

| Gene                            | Abs. Min.  | Default                            | Abs. Max.      |      |
|:--------------------------------|:-----------|:----------------------------------:|---------------:|:----:|
| Growth Temperature Range        | -30℃       | 0℃ - 20℃ - 30℃ - 50℃           | 80℃           | 🌡
| Growth Pressure Range           | 10kPa       | 25kPa - 51kPa - 100kPa - 200kPa   | 400kPa         | ↕
| Growth Speed Multiplier         | 75%         | 100%                              | 125%           | ⏱
| Light Per Day                   | 12min 30s   | 10min                             | 7min 30s       | ☀
| Darkness Per Day                | 6min 15s    | 5min                              | 3min 45s       | 🌑
| Gas Production                  | 75%         | 100%                              | 125%           | 💨
| Water Usage                     | 75%         | 100%                              | 125%           | 💧
| Undesired Gas Resistance        | 0.75kPa     | 1kPa                              | 1.2kPa         | 🛡☢
| Time Until Drought Damage|$\text{\textcolor{SpringGreen}{22min 30s}}$ | $\text{\textcolor{green}{30min}}$|$\text{\textcolor{green}{37min 30s}}$ | ⏳🚱
| Time Until Toxin Damage | $\text{\textcolor{orange}{3min 45s}}$|$\text{\textcolor{SpringGreen}{5min}}$|$\text{\textcolor{green}{6min 15s}}$| ⏳☢
| Time Until Frozen Damage | $\text{\textcolor{orange}{3min 45s}}$|$\text{\textcolor{SpringGreen}{5min}}$|$\text{\textcolor{green}{6min 15s}}$ | ⏳❄
| Time Until Overheat Damage | $\text{\textcolor{orange}{3min 45s}}$|$\text{\textcolor{SpringGreen}{5min}}$|$\text{\textcolor{green}{6min 15s}}$| ⏳🔥
| Time Until Suffocate Damage | $\text{\textcolor{green}{45min}}$| $\text{\textcolor{green}{1h}}$    |$\text{\textcolor{green}{1h 15min}}$| ⏳💫
| Time Until Low Pressure Damage  | 7min 30s    | $\text{\textcolor{green}{10min}}$ | 12min 30s      | ⏳⏬
| Time Until High Pressure Damage | 7min 30s    | $\text{\textcolor{green}{10min}}$ | 12min 30s      | ⏳⏫
| Time Until Light Damage         | 45min       | $\text{\textcolor{green}{1h}}$    | 1h 15min       | ⏳☀
| Time Until Darkness Damage      | 45min       | $\text{\textcolor{green}{1h}}$    | 1h 15min       | ⏳🌑

|Growth Stages|Growth|Mature|Seeding|Yield|
|-|-----|------|-------|-----|
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Hay0.png)|0| 0 | -1
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Hay1.png)|1| 0 | -1
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Hay2.png)|2| 0 | -1
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Hay3.png)|3| 0 | -1
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Hay4.png)|4| 1 | -1 |15x [Hay](#Hay)
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Hay5.png)|5| 1 | 1 |1x [Switchgrass Seed](#Switchgrass-Seed)


----------------------------------------------------------------------------------------------------------------------------------------

#### Switchgrass Seed

| Switchgrass Seed |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plant/SeedBag_Switchgrass.png)|| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Plant%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable | ❌ |
|Prefab Hash| 488360169
|Prefab Name| SeedBag_Switchgrass
|______________ **Item** ______________| ____________| ____________
| Stack Size | 10 |
| [Class](../wiki/Item-Classes#item-classes) | [Plant](#plants) | 11 <!--✅Confirmed 2.9.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | [Food](../wiki/Foods) | 4 <!--✅Confirmed 2.9.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature |  100℃ | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃| <!-- 300℃  -->
|__________ **Plant / Seed** __________| ____________| ____________
| Growth Time                           | 1h 6min 41s  |
| Can Be Planted                        | ✔
| Perennial                             | ✔ <!--✅Confirmed 7.9.2023✅-->
|___________ **Tradeable <sup>[?](../wiki/Trading)</sup>** ___________| ____________| ____________
| Buy Price                            | €66.66
| Sell Price                           | NA

----------------------------------------------------------------------------------------------------------------------------------------

## Fern  

> There was a time, when [Stationeers](..wiki/Factions#stationeers) had to make [Fenoxitone](../wiki/Reagents#Fenoxitone) powder using the [Reagent Processor](../wiki/Appliances#reagent-processor). Recent advances in technology allow you to use equivalent quantities of fern directly in recipes.

| Fern   |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plant/ItemFern.png)|| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Plant%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable | ❌ |
|Prefab Hash| 892110467
|Prefab Name| ItemFern
|______________ **Item** ______________| ____________| ____________
| Stack Size | 100| <!--✅Confirmed 7.9.2023✅-->
| [Class](../wiki/Item-Classes#item-classes) | [Plant](#plants) | 11       <!--⛔ Not Confirmed ⛔-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | [Resources]() | 3 <!--⛔ Not Confirmed ⛔-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature |  100℃ | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃| <!-- 300℃  -->
|______________ **Food** ______________| ____________| ____________
| Nutrition                            | 1      <!--✅Confirmed 7.9.2023✅-->
|_____________ **Decay** _____________| ____________| ____________
| Decay Rate                          | 0.0001
|__________ **Plant / Seed** __________| ____________| ____________
| Growth Time                           | 40min 1s  |
| Can Be Planted                        | ✔   <!--✅Confirmed 7.9.2023✅-->
| Perennial                             | ❌  <!--✅Confirmed 7.9.2023✅-->
|____________ **Reagents** ____________ |____________| ____________
| [Fenoxitone](../wiki/Reagents#Fenoxitone)| 1g|

| Gene                            | Abs. Min.  | Default                             | Abs. Max.      |      |
|:--------------------------------|:-----------|:-----------------------------------:|---------------:|:----:|
| Growth Temperature Range        | -30℃       | 0℃ - 20℃ - 30℃ - 50℃            | 80℃           | 🌡
| Growth Pressure Range           | 10kPa       | 25kPa - 51kPa - 100kPa - 200kPa    | 400kPa         | ↕
| Growth Speed Multiplier         | 75%         | 100%                               | 125%           | ⏱
| Light Per Day                   | 10min       | 8min                               | 6min           | ☀
| Darkness Per Day                | 6min 15s    | 5min                               | 3min 45s       | 🌑
| Gas Production                  | 75%         | 100%                               | 125%           | 💨
| Water Usage                     | 75%         | 100%                               | 125%           | 💧
| Undesired Gas Resistance        | 0.75kPa     | 1kPa                               | 1.2kPa         | 🛡☢
| Time Until Drought Damage | $\text{\textcolor{orange}{15min}}$ | $\text{\textcolor{orange}{20min}}$ | $\text{\textcolor{SpringGreen}{25min}}$  | ⏳🚱
| Time Until Toxin Damage | $\text{\textcolor{orange}{3min 45s}}$|$\text{\textcolor{SpringGreen}{5min}}$|$\text{\textcolor{green}{6min 15s}}$| ⏳☢
| Time Until Frozen Damage | $\text{\textcolor{red}{1min 30s}}$| $\text{\textcolor{red}{2min}}$| $\text{\textcolor{red}{2min 30s}}$| ⏳❄
| Time Until Overheat Damage  | $\text{\textcolor{red}{1min 30s}}$| $\text{\textcolor{red}{2min}}$| $\text{\textcolor{red}{2min 30s}}$| ⏳🔥
| Time Until Suffocate Damage | $\text{\textcolor{orange}{15min}}$ | $\text{\textcolor{orange}{20min}}$ | $\text{\textcolor{SpringGreen}{25min}}$ | ⏳💫
| Time Until Low Pressure Damage  | $\text{\textcolor{red}{1min 30s}}$| $\text{\textcolor{red}{2min}}$| $\text{\textcolor{red}{2min 30s}}$|⏳⏬
| Time Until High Pressure Damage | $\text{\textcolor{red}{1min 30s}}$| $\text{\textcolor{red}{2min}}$| $\text{\textcolor{red}{2min 30s}}$| ⏳⏫
| Time Until Light Damage         | 45min       | $\text{\textcolor{green}{1h}}$     | 1h 15min       | ⏳☀
| Time Until Darkness Damage      | 45min       | $\text{\textcolor{green}{1h}}$     | 1h 15min       | ⏳🌑

|Growth Stages|Growth|Mature|Seeding|Yield|
|-|-----|------|-------|-----|
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Fern0.png)|0| 0 | -1
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Fern1.png)|1| 0 | -1
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Fern2.png)|2| 0 | -1
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Fern3.png)|3| 0 | -1
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Fern4.png)|4| 1 | -1 | 2x [Fern](#fern)
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Fern5.png)|5| 1 | 1 | 1x [Fern Seeds](#Fern-Seeds)

----------------------------------------------------------------------------------------------------------------------------------------

### Fern Seeds

> Grow a [Fern](#Fern).

| Fern Seeds |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plant/SeedBag_Fern.png)|| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Plant%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable | ❌ |
|Prefab Hash| -1990600883
|Prefab Name| SeedBag_Fern
|______________ **Item** ______________| ____________| ____________
| Stack Size | 10 |
| [Class](../wiki/Item-Classes#item-classes) | [Plant](#plants) | 11   <!--⛔ Not Confirmed ⛔-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | [Food](../wiki/Foods) | 4  <!--⛔ Not Confirmed ⛔-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature |  100℃ | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃| <!-- 300℃  -->
|__________ **Plant / Seed** __________| ____________| ____________
| Growth Time                           | 40min 1s  |
| Can Be Planted                        | ✔
| Perennial                             | ❌  <!--✅Confirmed 7.9.2023✅-->
|___________ **Tradeable <sup>[?](../wiki/Trading)</sup>** ___________| ____________| ____________
| Buy Price                          | €33.33
| Sell Price                         | NA

----------------------------------------------------------------------------------------------------------------------------------------

## Darga Fern  

> A fern adapted by [Agrizero](../wiki/Factions#agrizero) to process a much greater volume of [Carbon Dioxide](../wiki/Gasses#Carbon-Dioxide) into [Oxygen](../wiki/Gasses#Oxygen) than an average plant.

* Darga ferns convert [Carbon Dioxide](../wiki/Gasses#Carbon-Dioxide) to [Oxygen](../wiki/Gasses#Oxygen) at the same rate, in all growth stages.

| Darga Fern|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plant/ItemFilterFern.png)|| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Plant%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable | ❌ |
|Prefab Hash| 266654416
|Prefab Name| ItemFilterFern
|______________ **Item** ______________| ____________| ____________
| Stack Size | 10| <!--✅Confirmed 7.9.2023✅-->
| [Class](../wiki/Item-Classes#item-classes) | [Plant](#plants) | 11 <!--⛔ Not Confirmed ⛔-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | [Resources]() | 3  <!--⛔ Not Confirmed ⛔-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature |  100℃ | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃| <!-- 300℃  -->
|__________ **Plant / Seed** __________| ____________| ____________
| Growth Time                           | 1h 20min 1s  |
| Can Be Planted                        | ✔   <!--✅Confirmed 7.9.2023✅-->
| Perennial                             | ❌ <!--✅Confirmed 7.9.2023✅-->
|___________ **Tradeable <sup>[?](../wiki/Trading)</sup>** ___________| ____________| ____________
| Buy Price                          | €500.00
| Sell Price                         | NA

| Gene                            | Abs. Min.  | Default                            | Abs. Max.      |      |
|:--------------------------------|:-----------|:----------------------------------:|---------------:|:----:|
| Growth Temperature Range        | -30℃       | 0℃ - 20℃ - 30℃ - 50℃           | 80℃           | 🌡
| Growth Pressure Range           | 10kPa       | 25kPa - 51kPa - 100kPa - 200kPa   | 400kPa         | ↕
| Growth Speed Multiplier         | 75%         | 100%                              | 125%           | ⏱
| Light Per Day                   | 12min 30s   | 10min                             | 7min 30s       | ☀
| Darkness Per Day                | 6min 15s    | 5min                              | 3min 45s       | 🌑
| Gas Production                  | 75%         | 100%                              | 125%           | 💨
| Water Usage                     | 75%         | 100%                              | 125%           | 💧
| Undesired Gas Resistance        | 0.75kPa     | 1kPa                              | 1.2kPa         | 🛡☢
| Time Until Drought Damage|$\text{\textcolor{SpringGreen}{22min 30s}}$ | $\text{\textcolor{green}{30min}}$ | $\text{\textcolor{green}{37min 30s}}$|⏳🚱
| Time Until Toxin Damage | $\text{\textcolor{orange}{3min 45s}}$|$\text{\textcolor{SpringGreen}{5min}}$|$\text{\textcolor{green}{6min 15s}}$| ⏳☢
| Time Until Frozen Damage | $\text{\textcolor{orange}{3min 45s}}$|$\text{\textcolor{SpringGreen}{5min}}$|$\text{\textcolor{green}{6min 15s}}$ | ⏳❄
| Time Until Overheat Damage | $\text{\textcolor{orange}{3min 45s}}$|$\text{\textcolor{SpringGreen}{5min}}$|$\text{\textcolor{green}{6min 15s}}$| ⏳🔥
| Time Until Suffocate Damage | $\text{\textcolor{green}{45min}}$| $\text{\textcolor{green}{1h}}$    |$\text{\textcolor{green}{1h 15min}}$| ⏳💫
| Time Until Low Pressure Damage  | 7min 30s    | $\text{\textcolor{green}{10min}}$ | 12min 30s      | ⏳⏬
| Time Until High Pressure Damage | 7min 30s    | $\text{\textcolor{green}{10min}}$ | 12min 30s      | ⏳⏫
| Time Until Light Damage         | 45min       | $\text{\textcolor{green}{1h}}$    | 1h 15min       | ⏳☀
| Time Until Darkness Damage      | 45min       | $\text{\textcolor{green}{1h}}$    | 1h 15min       | ⏳🌑

|Growth Stages|Growth|Mature|Seeding|Yield|
|-|-----|------|-------|-----|
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/DFern0.png)|0| 0 | -1
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/DFern1.png)|1| 0 | -1 
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/DFern2.png)|2| 0 | -1 
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/DFern3.png)|3| 0 | -1
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/DFern4.png)|4| 0 | -1
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/DFern5.png)|5| 1 | -1 |2x [Darga Fern](#Darga-Fern)

----------------------------------------------------------------------------------------------------------------------------------------
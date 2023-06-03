```
alias rVariable r0
define cConstant 273.15
alias dDevice d0
define DDeviceHash -41235624
```
```
alias dDeviceA d0
define DDEVICES -5246257
define cConstant 1.542
alias rDeviceA.Pressure r15
alias rDeviceA.Temperature r14
alias rDEVICES.Pressure r13
alias rDEVICES.Temperature r12
alias rDeviceA.TemperatureC r11

Program.Example.Main:
  brdns dDeviceA 3
    l rDeviceA.Pressure dDeviceA Pressure
    l rDeviceA.Temperature dDeviceA Temperature #__/<-
  lb rDEVICES.Pressure DDEVICES Pressure Average
  lb rDEVICES.Temperature DDEVICES Temperature Average
  yield
j Program.Example.Main 
```
# Overview
*Below shows the control flow diagram for how the run function works*
![class_diagram](https://github.com/Senior-Design-ZotPonics/ZotPonicsRaspPi/blob/master/wiki_content/software_diagram.png)

### ZotPonics.run
#### ZotPonics.run(*self,simulateAll=False,temperSim=False,humidSim=False,baseLevelSim=False,,plantHeightSim=False,demoMode=False*)
This function helps run the main control block logic for your ZotPonics hydroponics system.

> ### Parameters
>
> **simulateAll[bool]**: If True, It turns all the other boolean parameters to True.
>
> **temperSim[bool]**: If True, just return 0.0 for the the temperature data.
>
> **humidSim[bool]**: If True, just return 0.0 for the the humidity data.
>
> **baseLevelSim[bool]**: If True, just return 0.0 for the the base level data.
>
> **plantHeightSim<bool>**: If True, just return 0.0 for the plant height data
>
> **demoMode<bool>**: If True, the program will not collect sensor data or run "APPLY GROWTH FACTORS LOGIC"

> ### Returns
> *None*
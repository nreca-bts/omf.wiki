### Introduction
The VBAT model calculates the energy potential for thermal loads, an energy demand, and temperature settings. It returns the financial viability of using VBAT based on financial parameters. The results are outputed in three parts: the first, the _VBAT Energy Available & Demand Impact_, shows a range of how much power could be saved over a year long period, the state of charge of the virtual battery, the unadulterated demand, demand after vbat reductions to achieve monthly peak shaving, and the actual power saved and dispatched; the second, _Monthly Cost Comparison_, shows a breakdown of demand, energy, energy cost, demand charge, total cost, and savings on a monthly basis to compare cost and performance of the system without and with VBAT; the third, _Cash Flow Projection_ shows the yearly cashflows as well as the overall balance.
### Walkthrough
The model requires the user to select the load type. Each load type loads a set of default values as well as the number of devices, which can both be adjusted. Default values for the temperature settings are automatically loaded based on the device used, but can be changed. The next six parameters are for the financial analysis.

![VBAT_inputs](images/VBATinputs.jpg)

##### Demand File CSV Format
This file is a .csv file with 8760 points organized in a column. There are no column(s) titles, and no timestamps.

An example of a valid .csv:
```csv
1981
1903
1917
...
2436
2280
```

##### Temperature Curve File CSV Format
This file is a .csv file with 8760 points organized in a column. There are no column(s) titles, and no timestamps.

An example of a valid .csv:
```csv
12.8
13.2
14.3
...
19.5
20.1
```

### Model Results
**VBAT Energy Available & Demand Impact** - Shows an hourly breakdown of how much power(red), charge(purple), dispatched power(green), demand(grey), and demand with vbat dispatched(blue). Any area of the plot can be selected to zoom in. The zoom is reset by a button that appears on the upper right corner. By default dispatched power is toggled off. Any series can be toggled on/off by single clicking it's name.

![EnergyAndDemand](images/VBATEnergyAndDemand.JPG)

**Monthly Cost Comparison** - Shows a table of the monthly breakdown of the demand, energy, energy cost, demand charge, and total cost without and with VBAT. The last row is the savings generated from VBAT.

![MonthlyCostComparison](images/VBATMonthlyCostComparison.JPG)

**Cash Flow Projection** - Shows a graph that looks at the yearly cash flows (in blue) over the user specified duration, and the cumulation of cash flows (in black). The lower right corner displays the Net Present Value (NPV) and Simple Payback Period (SPP).

![CashFlowProjection](images/VBATCashFlowProjection.JPG)
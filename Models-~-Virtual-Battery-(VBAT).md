### Introduction
The VBAT model calculates the energy potential for a set of thermal loads, an energy demand, and temperature. It returns the financial viability of using VBAT based on thermal load and financial parameters. The results are outputed in four parts. The first, the "VBAT Power Available" shows a range of how much power could be saved over a year long period. The second, "VBAT Demand Impact" shows the energy reduction from the demand based on the maximum potential VBAT energy savings. The third, "Monthly Cost Comparison" shows a breakdown of demand, energy, energy cost, demand charge, total cost, and savings, on a monthly basis to compare cost and performance of the system without and with VBAT.
### Walkthrough
The model requires the user to select the load type, each load type loads a set of default values which can be adjusted as well as the number of devices. Default values for the temperature settings are automatically loaded based on the device used but can be changed. The next six parameters are for the financial analysis.

![VBAT_inputs](images/VBATinputs.jpg)

##### Demand File CSV Format
The demand file must be a comma separated value file (.csv). Microsoft Excel can output this format. It must have 2 columns named "timestamp" and "power". The timestamp values must be **ISO-8601** formatted values. The power values must be integer substation demand measurements in **kW**. The time stamps must be a full year of data with measurements every 1 hour. The result should be 8761 rows.

An example of a valid .csv:
```csv
timestamp,power
01/01/2013 00:00:00,1981
01/01/2013 01:00:00,1903
01/01/2013 02:00:00,1917
...
12/31/2013 22:00:00,2436
12/31/2013 23:00:00,2280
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
**Power Available** - Shows an hourly breakdown of VBAT power potential. Any area of the plot can be selected to zoom in. The zoom is reset by a button that appears on the upper right corner.

![PowerAvailable](images/VBATPowerAvailable.jpg)

**Demand Impact** - Shows an hourly breakdown of the demand without VBAT applied in purple and with VBAT applied in red.

![DemandImpact](images/VBATDemandImpact.JPG)

**Monthly Cost Comparison** - Shows a table of monthly breakdown of the demand, energy, energy cost, demand charge, and total cost without and with VBAT. The last row is the savings generated from VBAT.

![MonthlyCostComparison](images/VBATMonthlyCostComparison.JPG)

**CashFlowProjection** - Shows a graph that looks at the yearly cash flows (in blue) over the user specified duration and the cumulation of cash flows in black. The lower right corner displays the Net Present Value (NPV) and Simple Payback Period (SPP).

![CashFlowProjection](images/VBATCashFlowProjection.JPG)
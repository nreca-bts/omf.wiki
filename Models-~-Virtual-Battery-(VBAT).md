### Introduction
The VBAT model calculates the energy potential for a set of thermal loads, an energy demand, and temperature. It returns the financial viability of using VBAT based on thermal load and financial parameters. The results are outputed in four parts. The first, the "VBAT Power Available" shows a range of how much power could be saved over a year long period. The second, "VBAT Demand Impact" shows the energy reduction from the demand based on the maximum potential VBAT energy savings. The third, "Monthly Cost Comparison" shows a breakdown of demand, energy, energy cost, demand charge, total cost, and savings, on a monthly basis to compare cost and performance of the system without and with VBAT.
### Walkthrough
The model requires the user to select the load type, each load type loads a set of default values which can be adjusted as well as the number of devices. Default values for the temperature settings are automatically loaded based on the device used but can be changed. The next six parameters are for the financial analysis.

![VBAT_inputs](images/VBATinputs.jpg)

##### Demand File CSV Format
This file needs to be a .csv file with 8760 data points organized in a column. The title of this column needs to be 'power' all lowercase.

##### Temperature Curve File CSV Format
This file is a .csv file with 8760 points organized in a column. There are no column(s) titles, and no timestamps.

### Model Results
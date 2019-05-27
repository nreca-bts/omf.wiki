(Model in progress)

### Introduction
In coordination with the Pacific Northwest National Laboratory (PNNL), the OMF has integrated a linear programming model that stacks the benefits of direct load control across different revenue streams, by considering deferment strategies, regulation pricing, and other payment structures. Read more about our work with direct load control and the required inputs [here](https://github.com/dpinney/omf/wiki/Models-~-vbatDispatch).

### Inputs
#### Input CSV
Requires 8760 rows with the following columns (It is important to name the columns properly. They are case sensitive.)
* "Load (kW)": Demand curve in kW
* "Reg-dn Price ($/kWh)": Hourly regulation down pricing in dollars per kWh
* "Reg-up Price ($/kWh)": Hourly regulation up pricing in dollars per kWh

#### Temperature Curve
An 8760 temperature curve in degrees Celcius. Include no header.

#### G&T Curve (Option: G&T Peak)
An 8760 demand curve of the utility's G&T.
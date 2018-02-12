### Introduction

The Resilient Distribution model simulates the effect of weather hazards on the structure of an electrical distribution network.  Users are able to compare the results and cost of hardening various individual components with the integrity of the network.  The model uses General Fragility Model, GridlabD, and Resilient Distribution Tool as part of the data pipeline.

![solarEngineering](images/solarEngineering_solarEngineeringFull.png)

### How to Use the Model

The inputs are divided into two main categories: Financial and Simulation.  Financial inputs include the cost of the components, generator attributes, and specification of individual components to be affected by the model.  Simulation inputs comprise of defining the damage scenarios used by the model to calculate the results of hazardous weather.  Descriptions of the function of each input and their formatting can be found by hovering your mouse pointer over the input name

**Getting the Feeder Imported**
This is optional. You can start with a pre-imported feeder on omf.coop.

1. Open www.omf.coop in Chrome and go to the feeder tab of the home screen.
1. In the top-right of the menu bar, click "File".  You have the option of creating a new blank feeder or loading from an existing model.

**Modifying the Feeder**

1. Open your Feeder in gridEdit. Using the grid dropdown menu, choose duplicate, and name the duplicated feeder.
2. Select a node in the model that isn’t the substation.
3. Add a meter via the add dropdown menu.
4. Select the meter, then add an inverter to the meter.
5. Select the inverter, then add a solar object to the inverter.
6. With the solar object still selected, click edit, and set area to “105000 sf” and the efficiency
to “0.155”. This corresponds to a 1.4 MW installation. Warning: Gridlab-D crashes and gives cryptic error messages if even a single variable is specified incorrectly. Type carefully.
7. Save the feeder via the option in the Grid dropdown menu.
8. Create a new solarEngineering model with this feeder.


**XX Percent Distributed Solar**

1. Open the newly imported Feeder in gridEdit. Using the grid dropdown menu, choose duplicate, and
name the duplicated feeder.
2. Using the edit dropdown menu, put <XX> in the input box there, and click go on the “solar at meters” option.  This number represents the number of meters with a typical residential rooftop solar array.
3. Save the feeder.
4. Create a new solarEngineering model with this feeder.

Once you have a feeder with the desired solar systems on it, run the model.


### Model Results

The model will output the results directly below the model inputs. The graphs can be dynamically zoomed in and out on the page. The outputs of the solarEngineering model are:

Power Consumption from Transmission System- Chart showing the amount of power coming from the substation, distributed generation sources, and technical losses in watts.

![solarEngineering_PowerConsumption.png](images/solarEngineering_PowerConsumption.png)

Energy Balance- Graph of the total energy (in MWhs) by Source (where does it come from) and Destination (End use)

![solarEngineering_EnergyBalance](images/solarEngineering_EnergyBalance.png)

Regulator Tap Changes- Chart showing how the feeder’s taps change position over the simulation period.  If the model feeder does not include regulator taps then this graph will be hidden.

![solarEngineering_RegTap](images/solarEngineering_RegTap.png)

Cap Bank Activation- Graph showing which cap banks are active at what time.  If the model feeder does not include cap banks then this graph will be hidden.

![solarEngineering_CapBank](images/solarEngineering_CapBank.png)

Triplex Meter Voltages-Graph showing the minimum, mean, and max voltage values for the feeder during the simulation period.

![solarEngineering_MeterVoltage](images/solarEngineering_MeterVoltage.png)

System Voltage Map- Map of the feeder with the calculated voltage at each meter.

![solarEngineering_VoltageMap](images/solarEngineering_VoltageMap.png)

Irradiance- Graph of incoming solar power (global horizontal) in terms of watts/square foot calculated with TMY2 data.

Other Climate Variables- Graph of the rainfall, wind speed, temperature, and snow depth for every day of the simulation based on TMY2 data.

Study Details- Map showing location of the model simulation and table of model data.

### GridLAB-D Solar Object Conversion

GridLAB-D requires efficiency and area (sqft) ratings for its solar panel objects. Solar spec sheets report kW. To map from kW to the solar object's preferred inputs:

```
efficiency = 0.155
area = 75 ft^2/kW
```

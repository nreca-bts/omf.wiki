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

Once you have a feeder with the desired solar systems on it, run the model.


### Model Results

The model will output the results directly below the model inputs. The graphs can be dynamically zoomed in and out on the page. The outputs of the resilientDist model are:

Design Solution - Describes the model's recommendations for component resiliency within the model.
Scenario Solution - Describes the model's recommendations for line redundancy reduction. 

![resDistSolutionOutput.png](images/resDistSolutionOutput.png)

Download Output Data - Gives users the option of downloading the outputs of the component binaries of the Resilient Distribution Model.

![resDistOutputDL.png](images/resDistOutputDL.png)

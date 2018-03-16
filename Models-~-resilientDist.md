### Introduction

The Resilient Distribution model simulates the effect of weather hazards on the structure of an electrical distribution network.  Users are able to compare the results and cost of hardening various individual components with the integrity of the network.  The model uses General Fragility Model, GridlabD, and Resilient Distribution Tool as part of the data pipeline.

![resDistInputs](images/resDistInputs.png)

### How to Use the Model

The inputs are divided into two main categories: Financial and Simulation.  Financial inputs include the cost of the components, generator attributes, and specification of individual components to be affected by the model.  Simulation inputs comprise of defining the damage scenarios used by the model to calculate the results of hazardous weather.  Descriptions of the function of each input and their formatting can be found by hovering your mouse pointer over the input name

**Getting the Feeder Imported**
This is optional. You can start with a pre-imported feeder on omf.coop.

1. Open www.omf.coop in Chrome and go to the feeder tab of the home screen.
1. In the top-right of the menu bar, click "File".  You have the option of creating a new blank feeder or loading from an existing model.

**Modifying the Feeder**

1. Open your Feeder in the feeder editor. Import a feeder using the 'File' dropdown or create a new feeder from scratch
2. Add any desired components using the 'Add' dropdown menu.
3. Modify any components by clicking on them then clicking the 'Edit' button that is located on the pop-up menu.
4. Save the model using the 'File' dropdown menu.
5. Exit the feeder editor.

Once you have a feeder with the desired systems on it, run the model.


### Model Results

The model will output the results directly below the model inputs. The graphs can be dynamically zoomed in and out on the page. The outputs of the resilientDist model are:

Design Solution - Describes the model's recommendations for component resiliency within the model.
Scenario Solution - Describes the model's recommendations for line redundancy reduction. 

![resDistSolutionOutput.png](images/resDistSolutionOutput.png)

Download Output Data - Gives users the option of downloading the raw outputs of the component binaries of the Resilient Distribution Model.

![resDistOutputDL.png](images/resDistOutputDL.png)

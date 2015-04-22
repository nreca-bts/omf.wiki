### Introduction

The solarRates model allows a utility to calculate what impact member owned solar systems will have on their rates.  The model takes financial data from the utility as well as information about their members’ typical solar system to determine the average monthly bill for solar and non-solar customers as well as an “ideal” rate that balances all of the co-op’s costs and revenues.  The model uses pvWatts, an NREL model, to calculate how much energy the solar system will produce and Form 7 data to make the economic calculations.

![solarRates]( https://raw.githubusercontent.com/wiki/dpinney/omf/Solar_Model_Pictures/solarRates2.png)

### How to use the model

Before using this model, be sure that you have your utility’s Form 7, (“Financial and Operating Report Electric Distribution" (Op. Report - Distribution) on hand as the inputs primarily come from it.  For the Solar System Parameters, enter values based on what a typical residential solar array in your territory is.  See the reference section, or hover over the input name for a description of each input.  If you don’t know what a particular input is, you can leave it to the default value.  Be sure to enter all percentages in as whole numbers instead of decimals (5 instead of 0.05).  The Form 7 Financial Variables should be entered directly from the form, and to run the model a whole year of Form 7 Table R Variables are required.  Once all the inputs are filled click **Run Model**.  If any input is empty or the wrong type, the model will not run.  Once the model has run you can delete, publish, duplicate, or re-run the model.  Publishing the model will allow other OMF users to see your inputs and view the model’s results.  Duplicating it will create another model with a different name but all the same inputs.  Re-running the model allows the user to change inputs and see how they impact the results.  These options give users the ability to compare different economic, technical, or geographic scenarios.  

![ShareModel]( https://raw.githubusercontent.com/wiki/dpinney/omf/Solar_Model_Pictures/ShareModel.png)

### Model Results

The model will output the results directly below the model inputs.  The graphs can be dynamically zoomed in and out on the page.  The outputs of the solarRates model are:

Hourly System Performance- Breakdown of how much power was produced each hour of the simulation in Watts-AC as well as a line indicating the nameplate rating of the array.

Monthly System Performance- Graph showing how much energy was produced each month of the simulation in Wh-AC. Compares the amount of energy consumed from solar and from the G&T.

![solarRates_MonthlysystemPerformance]( https://raw.githubusercontent.com/wiki/dpinney/omf/Solar_Model_Pictures/solarRates_MonthlySystemPerformance2.png)

Annual Cash and Power Flow Model- Diagram showing where money and energy go in relation to the distribution utility.  Green lines represent money and orange lines represent energy.  The Consumer boxes show the average bill that each class of consumer pays monthly.  The center box shows how the utility rate changes with the addition of solar customers (BAU- Business as Usual).

![solarRates_FlowModel]( https://raw.githubusercontent.com/wiki/dpinney/omf/Solar_Model_Pictures/solarRates_FlowModel2.png)

Form 7.A Statement of Operations - Business as Usual Versus Residential Solar: Table comparing the expenses of the BAU and Solar scenarios for each of the Form 7 categories.

Monthly Data Table- Monthly breakdown of energy generated, customers served, kWh sold and revenue.

Climate- Graph of the weather for every day of the simulation based on TMY2 data.

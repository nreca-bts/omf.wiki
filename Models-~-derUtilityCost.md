omf.models.derUtilityCost is a new model currently under development. Check back in the coming months for updates!

# Table of Contents

# Introduction
(Describes the purpose of the model and the use cases it was developed to address.)

The derUtilityCost model evaluates the financial costs of enrolling and controlling behind-the-meter distributed energy resources (DERs) using the National Renewable Energy Laboratory (NREL) Renewable Energy Optimization Tool (REopt) and the OMF virtual battery dispatch module (vbatDispatch).

The estimated runtime of the model (for the first time; including building and compiling the REopt Julia system image) is about 8.5 minutes for MacOS running with an Apple M2 cpu. On a Windows machine, building the REopt Julia system image can take about 1.5 hours. Fortunately, after this initial run the model should compile much faster (on the order of 30 seconds to 1 min for the same MacOS system). 
 
# Walkthrough
(Descriptions of required input formats, how to prepare a custom model. Inputs from the default model are used as illustrative examples.)

## Inputs

### General Model Inputs
* <b> Demand Curve </b> (.csv file) — Default: utility_2018_kW_load.csv. The demand curve should be formatted as a .csv file with a length of 8760 values representing the hourly demand for one entire year. The demand curve should account for any existing photovoltaic installations and/or existing chemical battery storage systems owned by the utility such that net demand is portrayed. 
(.csv file) — Default: utility_2018_kW_load.csv. The demand curve should be formatted as a .csv file with a length of 8760 values representing the hourly demand for one entire year. Power generation from any existing photovoltaic installations and/or existing chemical battery storage systems owned by the utility should be removed such that only the remaining (net) demand is portrayed. 


* <b> Temperature Curve </b> (.csv file) —  Default: utility_CO_2018_temperatures.csv. This is assumed to be the outdoor air temperature corresponding to the utility’s service area.
* <b> Latitude </b> (decimal) —  The latitude coordinate of the utility’s approximate service area.
* <b> Longitude </b> (decimal) —  The longitude coordinate of the utility’s approximate service area.
* <b> Year </b> (int) —  The corresponding year for the Demand Curve values.

### Financial Inputs
* <b> URDB Label </b> (string) —  The string of letters and numbers found at the end of the URDB Rate URL. The URDB label is required for REopt to run a financial analysis using this utility rate information. To obtain a URDB label for your utility rate of interest, go to the [OpenEI Utility Rate Database](https://openei.org/wiki/Utility_Rate_Database) and look up the utility rate by entering the zip code, utility name, or country. 

<ol>

  <img width="1120" alt="OpenEI_URDB" src="https://github.com/user-attachments/assets/0e6d7b99-f406-4d78-98d2-5cb47e8faaa9" />
  <img width="1120" alt="OpenEI_URDB_example" src="https://github.com/user-attachments/assets/f8160910-50bb-4282-8226-d9a3f2a57fb5" />

</ol>

For example, https://openei.org/apps/IURDB/rate/view/5b75cfe95457a3454faf0aea would yield the URDB label 5b75cfe95457a3454faf0aea.
* <b> Use URDB label to determine demand charge? </b> (Yes/No) —  If yes, model will use the URDB label provided above to determine the demand charge rate. If no, specify the demand charge rate ($/kWh) below.
* <b> Demand Charge Cost ($/kW) </b> (decimal) - User-defined demand charge that the utility pays per kWh.
* <b> Financial Projection Length </b> (years) — Default: 25. The number of years to project out estimated financial savings. Must be between 1 and 75 years.
* <b> Energy Cost </b> ($/kWh) — Cost of energy bought by the utility. i.e. wholesale (not retail) cost.
* <b> Energy Compensation </b> ($/kWh) — The dollar amount per kWh compensated to the member-consumer.
* <b> Subsidy Amount </b> ($) — The total subsidy amount for the entire analysis duration.

### Chemical Energy Storage Device Inputs
* <b> Number of Home Chemical Batteries </b> (int) — Default: 100. Total number of residential chemical batteries to model.
* <b> Can grid charge? </b> (Yes/No) — Total number of residential chemical batteries to model.
* <b> Operational Power Capacity Cost </b> ($/kW) — Default: 20. Specify the operational cost per kW of enrolling and controlling a member-consumer's battery (e.g. the API usage cost).
* <b> Operational Energy Capacity Cost </b> ($/kWh) — Default: 60. Specify the operational cost per kWh of enrolling and controlling a member-consumer's battery (e.g. the API usage cost).
* <b> Battery Power Capacity </b> (kW) — Default: 5 kW. Specify the battery power capacity in kW for each individual battery enrolled by a member-consumer.
* <b> Battery Energy Capacity </b> (kWh) — Default: 13.5 kWh. Specify the battery energy capacity in kWh for each individual battery enrolled by a member-consumer.

### Thermal Energy Storage Inputs
* <b> Load Type </b> (None, Air Conditioner, Heat Pump, Water Heater) — Specify which thermal energy load type to model.
* <b> Number of Devices </b> (int) —  Total number of "Load Type" devices to simulate.
* <b> Rated Power </b> (kW) — 
* <b> Thermal Capacitance </b> (kWh/&deg;C) — 
* <b> Thermal Resistance </b> (&deg;C/kW) — 
* <b> Coefficient of Performance </b> (decimal) —  A ratio that measures the efficiency of devices such as heat pumps, air conditioners, refrigerators, etc. It is defined as the amount of useful heating or cooling provided divided by the amount of electrical energy consumed. Must be a number between 1 and 3.5.
* <b> Temperature Setpoint </b> (&deg;C) — 
* <b> Temperature Deadband </b> (&deg;C) — 
* <b> Unit Cost </b> ($/unit) — 
* <b> Upkeep Cost </b> ($/unit/year) — 
* <b> Demand Charge Cost </b> ($/kW) — 
* <b> Energy Cost </b> ($/kWh) — 
* <b> Financial Projection Length </b> (years) — 
* <b> Discount Rate </b> (%) — 

### (To be added)
* <b> Diesel Generator </b> (Yes/No) —  Include Diesel Generator in analysis or not.

## Model Results
(Descriptions of model outputs and how to interpret them in context of the model use case(s).)

### Plot: DER Serving Load Overview

### Plot: Thermal Battery Power Profile

### Plot: Chemical BESS State of Charge

### Table: Monthly Cost Comparison

### Plot: Cash Flow Projection

### Raw Input and Output Files
* vbatResults.json
* temp.csv
* demand.csv
* Scenario_test_POST.json (need to remove)
* REoptInputs.json
* reopt_input_scenario.json
* results.json
* Plot_DerServingLoadOverview.html
* PPID.txt
* allInputData.json
* allOutputData.json
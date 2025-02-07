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
<ul>
<li> <b> Demand Curve </b> (.csv file) — Default: utility_2018_kW_load.csv. The demand curve should be formatted as a .csv file with a length of 8760 values representing the hourly demand for one entire year. The demand curve should account for any existing photovoltaic installations and/or existing chemical battery storage systems owned by the utility such that net demand is portrayed. 
(.csv file) — Default: utility_2018_kW_load.csv. The demand curve should be formatted as a .csv file with a length of 8760 values representing the hourly demand for one entire year. Power generation from any existing photovoltaic installations and/or existing chemical battery storage systems owned by the utility should be removed such that only the remaining (net) demand is portrayed. </li>

<li> <b> Temperature Curve </b> (.csv file) —  Default: open-meteo-denverCO-noheaders.csv. This is assumed to be the outdoor air temperature corresponding to the utility’s service area and time of the provided Demand Curve. The format is the same as the Demand Curve: a .csv file with a length of 8760 values representing the hourly temperature data in degrees Fahrenheit for the entire year. To acquire a temperature curve, go to: 

[OpenMeteo Historical Weather Data API](https://open-meteo.com/en/docs/historical-weather-api#latitude=39.986&longitude=-104.812&start_date=2018-01-01&end_date=2018-12-31&temperature_unit=fahrenheit&timezone=America%2FDenver) 

<ul> 
<li> Enter the latitude and longitude of the utility or cooperative service area. </li>
<li> The timezone should be the local time corresponding to the Demand Curve data. </li>
<li> Enter the Start Date (ex. 2018-01-01) and End Date (ex. 2018-12-31). </li>
<li> Under the Hourly Weather Variables section, select “Temperature” only. </li>
<li> Under Settings, select the Temperature Unit to be Fahrenheit. The other options may be left as the default values.</li>
<li> Under API Response, reload the chart by pressing the “Reload Chart” button. </li>
<li> Download the .csv file by clicking the “Download CSV” button located under the API Response Chart that was just reloaded. </li>
<br>
<b> AFTER DOWNLOADING THE .CSV, YOU MUST EDIT THE .CSV FILE BY DOING THE FOLLOWING:</b>
<ul>
<li> Open the .csv file after downloading. It may be in your Downloads folder, or wherever your files go when they are downloaded. You want to be able to make changes and edit the file (e.g. the easiest way would be to open the file in Excel, Google Sheets, CryptPad Spreadsheet, OnlyOffice Spreadsheet, or some other spreadsheet program). The .csv file should look like this: </li>
<img width="703" alt="open-meteo-googlesheet-example" src="https://github.com/user-attachments/assets/3ebdecc0-7b0c-4e6e-93e3-f7e23a7b19bd" />
<li> Delete the header rows and the timestamp column. The .csv file should look like this when you upload it to derUtilityCost:</li>
<img width="704" alt="open-meteo-googlesheets-example-edited" src="https://github.com/user-attachments/assets/3f844fba-bd95-458b-a6c0-c591e6e871d3" />
<li> Be sure that there are 8760 rows total. Save the file (e.g. if you’re using Google Sheets, go to File > Download > Comma Separated Values (.csv). Now you can upload the .csv file to the Temperature Curve input!</li>

</ul>
</ul>


</li>

<li> <b> Latitude </b> (decimal) —  The latitude coordinate of the utility’s approximate service area. </li>
<li> <b> Longitude </b> (decimal) —  The longitude coordinate of the utility’s approximate service area. </li>
<li> <b> Year </b> (int) —  The corresponding year for the Demand Curve values. </li>
</ul>

### Financial Inputs
* <b> URDB Label </b> (string) —  The string of letters and numbers found at the end of the URDB Rate URL. The URDB label is required for REopt to run a financial analysis using this utility rate information. To obtain a URDB label for your utility rate of interest, go to the [OpenEI Utility Rate Database](https://openei.org/wiki/Utility_Rate_Database) and look up the utility rate by entering the zip code, utility name, or country. 

<ol>

  <img width="1120" alt="OpenEI_URDB" src="https://github.com/user-attachments/assets/0e6d7b99-f406-4d78-98d2-5cb47e8faaa9" />
  <img width="1120" alt="OpenEI_URDB_example" src="https://github.com/user-attachments/assets/f8160910-50bb-4282-8226-d9a3f2a57fb5" />

</ol>

For example, this URDB rate webpage https://openei.org/apps/IURDB/rate/view/5b75cfe95457a3454faf0aea would yield the URDB label 5b75cfe95457a3454faf0aea.
<ul>
<li> <b> Demand Charge Cost ($/kW) </b> (decimal) - User-defined demand charge that the utility pays per kWh. </li>
<li> <b> Financial Projection Length </b> (years) — Default: 25. The number of years to project out estimated financial savings. Must be between 1 and 75 years. </li>
<li> <b> Energy Cost </b> ($/kWh) — Cost of energy bought by the utility. i.e. wholesale (not retail) cost. </li>
<li> <b> Energy Compensation </b> ($/kWh) — The dollar amount per kWh compensated to the member-consumer. </li>
<li> <b> Subsidy Amount </b> ($) — The total subsidy amount for the entire analysis duration. </li>
</ul>

### Home Fossil Fuel Generator Device Inputs
<ul>
<li> <b> Number of Home Natural Gas Generators </b> (int) — Default: 1000. Total number of home natural gas generators to model.</li>
<li> <b> Average Generator Capacity (kW) </b> (float) — Default: 18. The average capacity size (kW) of each home fossil fuel generator. The default value is based on a Generac 20 kW natural gas generator. </li>
<li> <b> Available Fuel (btu) </b> (float) — Default: 301000. Specify the maximum amount of generator fuel available (btu) per device. </li>
<ul> <li> The model will convert the available fuel amount given in units of btu to units of gallons (this is because the REopt model requires gallons to run that model) by assuming that 1 gallon of natural gas = 85,098 Btu, according to https://www.amerigas.com/amerigas-blog/propane/geeking-out-over-propane. For example: 301,000 btu divided by 85,098 btu/gallon gives about 3.53 gallons of natural gas. </li> </ul>

<li> <b> Fuel Cost ($/mbtu) </b> (float) — Default: 3.986. Specify the cost in USD per million BTU of fuel used for the generator. </li>
<ul> <li> Similar to the Available Fuel btu to gallon conversion, the model will convert the available fuel cost amount from dollars per btu to dollars per gallon (as the REopt model requires units of dollars per gallons) assuming that 1 gallon = 85,098 Btu. For example: $3.986/mbtu divided by 1,000,000 (to convert mbtu to btu) then multiplied by 85,098 btu/gallon gives about $0.339/gallon for natural gas. </li> </ul>

</ul>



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
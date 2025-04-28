❗<b> NOTE </b> ❗ omf.models.derConsumer is a new model currently under development. Check back in the coming months for updates!


# Introduction
TODO: 
* Describe the purpose of the model and the use cases it was developed to address.

The derConsumer model evaluates the financial cost-benefit for a residential consumer interested in installing or enrolling behind-the-meter distributed energy resources (DERs) with their electric utility or cooperative.

This model uses the National Renewable Energy Laboratory's Renewable Energy Optimization Tool (REopt) and the OMF virtual battery dispatch module (vbatDispatch).

The estimated runtime of the model (for the first time; including building and compiling the REopt Julia system image) is about 8.5 minutes for MacOS running with the Apple M2 architecture. On a Windows machine, building the REopt Julia system image can take about 1.5 hours. Fortunately, after this initial run the model should compile much faster (on the order of 30 seconds for the same MacOS system). 
 
# Walkthrough
(Descriptions of required input formats, how to prepare a custom model. Inputs from the default model are used as illustrative examples.)

## Inputs
### General Model Inputs
* <b> Demand Curve </b> (.csv file) — Default: residential_PV_load.csv. The demand curve should be formatted as a .csv file with a length of 8760 values representing the hourly demand for one entire year. The demand curve should be provided by your electric utility or cooperative. 
* <b> Temperature Curve </b> (.csv file) —  Default: residential_extended_temperatures.csv
* <b> Energy Rate Curve </b> (.csv file) — Default: TOU_rate_schedule.csv. The energy rate curve should be formatted as a .csv file with a length of 8760 values representing the hourly energy rate for one entire year. This could be your Time of Use (TOU) rate schedule where the energy rate fluctuates depending on the hour of the day. The energy rate curve should be provided by your electric utility or cooperative.
* <b> Latitude </b> (decimal) —  The latitude coordinate of the member-consumer’s house or meter.
* <b> Longitude </b> (decimal) —  The longitude coordinate of the member-consumer’s house or meter.
* <b> Year </b> (int) —  The year corresponding to the Demand Curve values.

### Financial Inputs
* <b> URDB Label </b> (string) — Default: 5b311c595457a3496d8367be. The Utility Rate Database (URDB) is a free database containing rate structure information for utilities and cooperatives in parts of Turtle Island (e.g. the United States). 
This is the string of letters and numbers found at the end of the Utility Rate Database (URDB) URL. For example, https://openei.org/apps/IURDB/rate/view/5b311c595457a3496d8367be would yield the URDB label 5b311c595457a3496d8367be. The default case is United Power Cooperative’s Residential TOU rate structure. (Note: Be sure to not include the “#3__Energy”, “#2__Demand”, or “#1__Basic_Information” in the URDB label. This can be seen at the end of the website link when retrieving your URDB label: https://apps.openei.org/USURDB/rate/view/66a13566e90ecdb7d40581d2#3__Energy. This happens when you have clicked on one of those pages to view the rate information.)
* <b> Discount Rate </b> (%) — Default: 1. The discount rate is used to devalue future incomes in the financial analysis (e.g. when calculating to NPV, for example). Income received now is more valuable than income received later.
* <b> Financial Projection Length </b> (years) — Default: 25. Number of years to project out the estimated savings. Must be between 1 and 75 years. Note that since the input Demand Curve and Energy Rate Curve are only given for the first year of the analysis, all subsequent years will duplicate the first year’s costs and savings. For example, if the total savings for the first year amount to $100 and the Financial Projection Length is 10 years, then each year will use $100 as the savings.
* <b> Energy Compensation Rate </b> ($/kWh) — Default: 0.1. The dollar amount paid to you by the utility for each kWh borrowed for each DER technology (e.g. fossil fuel generator, chemical BESS, and all thermal technologies). 
* <b> Home BESS - Upfront Subsidy Amount </b> ($) — Default: 100.0. The total upfront dollars paid to you by the utility for enrolling your home battery (not including any recurring subsidies).
* <b> Home BESS - Monthly Recurring Subsidy Amount </b> ($) — Default: 55.0. The total monthly recurring dollars paid to you by the utility for keeping your home battery enrolled (not including any upfront subsidies).
* <b> Home Heat Pump - Upfront Subsidy Amount </b> ($) — Default: 25.0. The total upfront dollars paid to you by the utility for enrolling your heat pump (not including any recurring subsidies).
* <b> Home Heat Pump - Monthly Recurring Subsidy Amount </b> ($) — Default: 5.0. The total monthly recurring dollars paid to you by the utility for keeping your home heat pump enrolled (not including any upfront subsidies).
* <b> Home Air Conditioner - Upfront Subsidy Amount </b> ($) — Default: 25.0. The total upfront dollars paid to you by the utility for enrolling your air conditioner (not including any recurring subsidies).
* <b> Home Air Conditioner - Monthly Recurring Subsidy Amount </b> ($) — Default: 5.0. The total monthly recurring dollars paid to you by the utility for keeping your home air conditioner enrolled (not including any upfront subsidies).
* <b> Home Water Heater - Upfront Subsidy Amount </b> ($) — Default: 25.0. The total upfront dollars paid to you by the utility for enrolling your water heater (not including any recurring subsidies).
* <b> Home Water Heater - Monthly Recurring Subsidy Amount </b> ($) — Default: 5.0. The total monthly recurring dollars paid to you by the utility for keeping your home water heater enrolled (not including any upfront subsidies).
* <b> Home Generator - Upfront Subsidy Amount </b> ($) — Default: 25.0.  The total upfront dollars paid to you by the utility for enrolling your home generator (not including any recurring subsidies). 
* <b> Home Generator - Monthly Recurring Subsidy Amount </b> ($) — Default: 5.0. The total monthly recurring dollars paid to you by the utility for keeping your home generator enrolled (not including any upfront subsidies).

### Fossil Fuel Generator Device Inputs
| Fuel Type     | Efficiency    | Fuel Cost     | Available Fuel |
| ------------- | ------------- | ------------- | -------------  |
| Natural Gas   | 30%           |$0.00386/cu.ft.| 1000 cu.ft.    |
| Propane       | 25%           |$2.70/gallon   | 1000 gallons   |
|Diesel[[1]](#1)| 35%           |$3.80/gallon   | 1000 gallons   |
| Gasoline      | 25%           |$3.17/gallon   | 1000 gallons   |
The model assumes these default inputs when the specified Fuel Type is selected. 

<ul>
<li> <b> Enable Use of Fossil Fuel Generator? </b> (Yes/No) — Default: Yes. If yes, the model will run with a fossil fuel generator. If no, the fossil fuel generator will not be included in the analysis. 
<li> <b> Fuel Type </b> (Natural Gas|Propane|Diesel|Gasoline) — Default: Diesel. Type of fossil fuel used for the generator. 
<li> <b> Rated Power Capacity </b> (kW) — Default: . 
<li> <b> Efficiency </b> (%) — Default: . 
<li> <b> Retrofit Cost </b> ($) — Default: . 
<li> <b> Available Fuel </b> (For Natural Gas: cubic feet. For all other liquid fuels: gallons) — Default: 1000. 
<li> <b> Fuel Cost </b> (For Natural Gas: $/cu.ft. For all other liquid fuels: $/gallon) — Default: 3.80.  
<li> <b> Generator Replacement Cost </b> ($/kW) — Default: . 
<li> <b> Generator Lifetime </b> (years) — Default: . 
<li> <b> Cost </b> (kW) — Default: . 
<li> <b> Cost </b> (kW) — Default: . 
</ul>

### Chemical Battery Energy Storage System (BESS)
<ul>
<li> <b> Enable Use of Home Chemical BESS? </b> (Yes/No) — If yes, model will run with a home chemical battery.
<li> <b> Battery Power Capacity </b> (kW) — Specify the home chemical battery power capacity in kW.
<li> <b> Battery Energy Capacity </b> (kWh) — Specify the home chemical battery energy capacity in kWh. 
<li> <b>  Retrofit Cost </b> ($) — Specify the cost to enable the battery for utility control. Typically, the BESS will already be enabled and this cost will be 0.
<li> <b> Portion of Charge Shared with Utility </b> (%) — The maximum percentage of full charge that you will allow the utility to use at any time. 
<li> <b> Battery Replacement Power Cost ($/kW) </b> — Specify the cost of replacing the battery inverter at the specified year in $/kW.
<li> <b> Battery Replacement Energy Cost ($/kWh) </b> — Specify the cost of replacing the battery capacity at the specified year in $/kWh.  

> NOTE: The total battery replacement cost is modeled as (BESS Power Capacity in kW) * ($324/kW) + (BESS Energy Capacity in kWh) * ($351/kWh). These values were derived by reducing the 2022 values from Figure 4 in [NREL FY23 OSTI](https://www.nrel.gov/docs/fy23osti/85332.pdf) to 90%.

<li> <b>  Battery Lifetime </b> (years) —  Specify a year in which the battery cells will be replaced at the cost specified in Battery Replacement Capacity Cost. Input is an integer less than or equal to the analysis period in years.
<li> <b>  Inverter Replacement Cost </b> ($) — Specify the cost of replacing the inverter.
<li> <b> Inverter Lifetime </b> (years) — Specify a year in which the battery inverter will be replaced at the cost specified in Battery Replacement Power Cost. Input is an integer less than or equal to the analysis period in years.

</ul> 



### Thermal Energy Storage Inputs
#### Water Heater

* <b> Enable Water Heater? </b> (Yes/No) — If yes, model will run with a home water heater.  
* <b> Rated Power </b> (kW) — Maximum input power of the water heater. Must be a positive rational number between 0.1 and 7.2.  
* <b> Retrofit Cost </b> ($) — Cost to equip water heater to respond to utility load control signals. E.g. for a virtual power plant program, this would be the cost of installing a Wi-Fi enabled water heater control unit, typically about $175 (see [Aquanta Smart Electric Water Heater Controller](https://www.nysegsmartsolutions.com/Water-Fixtures/I-AQCAG100E-01-XXXX-XXXX-V1.html?srsltid=AfmBOoo--7Idu156g5c0j01oWowfjP4G50-wJW0ENwo3sZHoE7iQsvuL)). 
* <b> Thermal Capacitance </b> (kWh/°C) — Thermal capacitance of the water tank. Must be between 0.2 and 2.5 with exactly one decimal digit.  
* <b> Thermal Resistance </b> (°C/kW) — Thermal resistance of the water tank. Must be between 1.5 and 140.  
* <b> Coefficient of Performance </b> — Coefficient of performance for the water heater. Must be between 1 and 3.5 
* <b> Temperature Setpoint </b> (°C) — Target temperature for the tank, set at the thermostat. Must be between 1.7 and 54.  
* <b> Temperature Deadband </b> (°C) — Deadband around the setpoint; avoids excessive cycling of heat pump. Must be between 0.125 and 2.  




#### Air Conditioner


#### Heat Pump



## Model Results
(Descriptions of model outputs and how to interpret them in context of the model use case(s).)

### Plot: DER dispatch schedule with new BESS

### Plot: DER Serving Load Overview (using REopt)

### Table: Monthly Cost Comparison

### Plot: Cash Flow Projection

## References
<a id="1">[1]</a> 
Thermal Efficiency of diesel fuel can range [from 35-45%.](https://www.ourmechanicalcenter.com/archives/12117) We conservatively chose 30%.
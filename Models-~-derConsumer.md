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
<ul>
<li> <b> Demand Curve </b> (.csv file) — Default: residential_PV_load.csv. The demand curve should be formatted as a .csv file with a length of 8760 values representing the hourly demand (kW) for one entire year beginning on January 1. You may be able to obtain a demand curve from your electric utility or cooperative. 
<li> <b> Temperature Curve </b> (.csv file) —  Default: residential_extended_temperatures.csv
<li> <b> Energy Rate Curve </b> (.csv file) — Default: TOU_rate_schedule.csv. The energy rate curve should be formatted as a .csv file with a length of 8760 values representing the hourly energy rate for one entire year. This could be your Time of Use (TOU) rate schedule where the energy rate fluctuates depending on the hour of the day. The energy rate curve should be provided by your electric utility or cooperative.
<li> <b> Latitude </b> (decimal) —  The latitude coordinate of the member-consumer’s house or meter.
<li> <b> Longitude </b> (decimal) —  The longitude coordinate of the member-consumer’s house or meter.
<li> <b> Year </b> (int) —  The year corresponding to the Demand Curve values.
</ul>

### Financial Inputs
<ul>
<li> <b> URDB Label </b> (string) — Default: 5b311c595457a3496d8367be. The Utility Rate Database (URDB) is a free database containing rate structure information for utilities and cooperatives in parts of Turtle Island (e.g. the United States). The default case is United Power Cooperative’s Residential TOU rate structure. You can obtain the URDB label by copying the string of letters and numbers found at the end of the Utility Rate Database (URDB) URL. For example, 

`https://openei.org/apps/IURDB/rate/view/5b311c595457a3496d8367be`

would yield the URDB label:  `5b311c595457a3496d8367be` 

> NOTE: Be sure to not include the 
`“#3__Energy”, “#2__Demand”, or “#1__Basic_Information”` 
in the URDB label. This can be seen at the end of the website link when retrieving your URDB label: 
`https://apps.openei.org/USURDB/rate/view/66a13566e90ecdb7d40581d2\#3__Energy` This happens when you have clicked on one of those pages to view the rate information.) 

[[5]](#5)

<li> <b> Discount Rate </b> (%) — Default: 1. The discount rate is used to devalue future incomes in the financial analysis (e.g. when calculating to NPV, for example). Income received now is more valuable than income received later.
<li> <b> Financial Projection Length </b> (years) — Default: 25. Number of years to project out the estimated savings. Must be between 1 and 75 years. Note that since the input Demand Curve and Energy Rate Curve are only given for the first year of the analysis, all subsequent years will duplicate the first year’s costs and savings. For example, if the total savings for the first year amount to $100 and the Financial Projection Length is 10 years, then each year will use $100 as the savings.
<li> <b> Energy Compensation Rate </b> ($/kWh) — Default: 0.1. The dollar amount paid to you by the utility for each kWh borrowed for each DER technology (e.g. fossil fuel generator, chemical BESS, and all thermal technologies). 
<li> <b> Home BESS - Upfront Subsidy Amount </b> ($) — Default: 100.0. The total upfront dollars paid to you by the utility for enrolling your home battery (not including any recurring subsidies).
<li> <b> Home BESS - Monthly Recurring Subsidy Amount </b> ($) — Default: 55.0. The total monthly recurring dollars paid to you by the utility for keeping your home battery enrolled (not including any upfront subsidies).
<li> <b> Home Heat Pump - Upfront Subsidy Amount </b> ($) — Default: 25.0. The total upfront dollars paid to you by the utility for enrolling your heat pump (not including any recurring subsidies).
<li> <b> Home Heat Pump - Monthly Recurring Subsidy Amount </b> ($) — Default: 5.0. The total monthly recurring dollars paid to you by the utility for keeping your home heat pump enrolled (not including any upfront subsidies).
<li> <b> Home Air Conditioner - Upfront Subsidy Amount </b> ($) — Default: 25.0. The total upfront dollars paid to you by the utility for enrolling your air conditioner (not including any recurring subsidies).
<li> <b> Home Air Conditioner - Monthly Recurring Subsidy Amount </b> ($) — Default: 5.0. The total monthly recurring dollars paid to you by the utility for keeping your home air conditioner enrolled (not including any upfront subsidies).
<li> <b> Home Water Heater - Upfront Subsidy Amount </b> ($) — Default: 25.0. The total upfront dollars paid to you by the utility for enrolling your water heater (not including any recurring subsidies).
<li> <b> Home Water Heater - Monthly Recurring Subsidy Amount </b> ($) — Default: 5.0. The total monthly recurring dollars paid to you by the utility for keeping your home water heater enrolled (not including any upfront subsidies).
<li> <b> Home Generator - Upfront Subsidy Amount </b> ($) — Default: 25.0.  The total upfront dollars paid to you by the utility for enrolling your home generator (not including any recurring subsidies). 
<li> <b> Home Generator - Monthly Recurring Subsidy Amount </b> ($) — Default: 5.0. The total monthly recurring dollars paid to you by the utility for keeping your home generator enrolled (not including any upfront subsidies).
</ul>

### Fossil Fuel Generator Device Inputs
The model assumes these default inputs when the specified Fuel Type is selected.

| Fuel Type     | Efficiency    | Fuel Cost[[1]](#1) | Available Fuel |
| :---: | --- | --- | --- |
| Natural Gas | 30\%[[4]](#4) |\$0.00386/cu.ft.| 1000 cu.ft.    |
| Propane  | 25\%[[2]](#2)[[4]](#4)  |\$2.70/gallon   | 1000 gallons   |
| Diesel  | 35\%[[3]](#3)[[4]](#4)  |\$3.80/gallon   | 1000 gallons   |
| Gasoline | 25\%[[3]](#3)[[4]](#4)  |\$3.17/gallon   | 1000 gallons   |

<ul>
<li> <b> Enable Use of Fossil Fuel Generator? </b> (Yes/No) — Default: Yes. If yes, the model will run with a fossil fuel generator. If no, the fossil fuel generator will not be included in the analysis.
<li> <b> Fuel Type </b> (Natural Gas|Propane|Diesel|Gasoline) — Default: Diesel. Type of fossil fuel used for the generator. 
<li> <b> Rated Power Capacity </b> (kW) — Default: 5. Specify the operating power of the fossil fuel generator.
<li> <b> Efficiency </b> (\%) — Default: 35. Specify the efficiency of the generator. The default value assumes a diesel fuel generator. 
<li> <b> Retrofit Cost </b> (\$) — Default: 0.0. Specify the cost to enable the generator for utility control.
<li> <b> Available Fuel </b> — Default: 1000. Specify the annual amount of generator fuel available. For natural gas, this input expects units of cubic feet. For all other liquid fuels, the expected units are gallons. The default value assumes a diesel fuel generator with 1000 gallons of fuel available. 
<li> <b> Fuel Cost </b> — Default: 3.80. Specify the cost of fuel used for the generator. For natural gas, this input expects units of \$/cubic foot. For all other liquid fuels, the expected units are \$/gallon. The default value assumes a diesel fuel generator.
<li> <b> Generator Replacement Cost </b> (\$/kWh) — Default: 450. Specify the cost of replacing the generator in the specified year in \$/kW. 
<li> <b> Generator Lifetime </b> (years) — Default: 15. Specify after how many years in which the generator will be replaced at the cost specified in the Generator Replacement Cost input. Input is an integer less than or equal to the analysis period in years.
</ul>

### Chemical Battery Energy Storage System (BESS)
<ul>
<li> <b> Enable Use of Home Chemical BESS? </b> (Yes/No) — Default: Yes. If Yes, model will run with a home chemical battery. If No, the model will not run with a home chemical battery.
<li> <b> Battery Power Capacity </b> (kW) — Default: 5. Specify the home chemical battery power capacity in kW.
<li> <b> Battery Energy Capacity </b> (kWh) — Default: 13.5. Specify the home chemical battery energy capacity in kWh. 
<li> <b> Retrofit Cost </b> ($) — Default: 0.0. Specify the cost to enable the battery for utility control. Typically, the BESS will already be enabled and this cost will be 0.
<li> <b> Portion of Charge Shared with Utility </b> (%) — Default: 20. The maximum percentage of full charge that you will allow the utility to use at any time.
<li> <b> Battery Replacement Power Cost ($/kW) </b> — Default: 324.0. Specify the cost of replacing the battery inverter at the specified year in $/kW.
<li> <b> Battery Replacement Energy Cost ($/kWh) </b> — Default: 351.0. Specify the cost of replacing the battery capacity at the specified year in $/kWh.  

> NOTE: The total battery replacement cost is modeled as (BESS Power Capacity in kW) * ($324/kW) + (BESS Energy Capacity in kWh) * ($351/kWh). These values were derived by reducing the 2022 values from Figure 4 in [NREL FY23 OSTI](https://www.nrel.gov/docs/fy23osti/85332.pdf) to 90%.

<li> <b>  Battery Lifetime </b> (years) — Default: 10. Specify a year in which the battery cells will be replaced at the cost specified in Battery Replacement Capacity Cost. Input is an integer less than or equal to the analysis period in years.
<li> <b>  Inverter Replacement Cost </b> ($) — Default: 2400. Specify the cost of replacing the inverter.
<li> <b> Inverter Lifetime </b> (years) — Default: 10. Specify a year in which the battery inverter will be replaced at the cost specified in Inverter Replacement Cost. Input is an integer less than or equal to the analysis period in years.
</ul> 

### Thermal Energy Storage Inputs

#### Air Conditioner
<ul> 
<li> <b> Enable Air Conditioner? </b> (Yes/No) — Default: Yes. If Yes, the model will run with a home air conditioner. If No, the model will not run with a home air conditioner.  
<li> <b> Rated Power </b> (kW) — Default: 5.6. Maximum input power of the air conditioner. Must be a positive rational number between 0.1 and 7.2.  
<li> <b> Retrofit Cost </b> ($) — Default: 13. Cost to equip air conditioner to respond to utility load control signals. E.g. for a virtual power plant program, this would be the cost of installing a Wi-Fi enabled air conditioner control unit, typically about \$13. [[5]](#5)
<li> <b> Thermal Capacitance </b> (kWh/°C) — Thermal capacitance of the water tank. Must be between 0.2 and 2.5 with exactly one decimal digit.  
<li> <b> Thermal Resistance </b> (°C/kW) — Thermal resistance of the water tank. Must be between 1.5 and 140.  
<li> <b> Coefficient of Performance </b> — Coefficient of performance for the water heater. Must be between 1 and 3.5 
<li> <b> Temperature Setpoint </b> (°C) — Target temperature for the tank, set at the thermostat. Must be between 1.7 and 54.  
<li> <b> Temperature Deadband </b> (°C) — Deadband around the setpoint; avoids excessive cycling of heat pump. Must be between 0.125 and 2.  
</ul> 

#### Heat Pump
<ul> 
<li> <b> Enable Water Heater? </b> (Yes/No) — If yes, model will run with a home water heater.  
<li> <b> Rated Power </b> (kW) — Maximum input power of the water heater. Must be a positive rational number between 0.1 and 7.2.  
<li> <b> Retrofit Cost </b> ($) — Cost to equip water heater to respond to utility load control signals. E.g. for a virtual power plant program, this would be the cost of installing a Wi-Fi enabled water heater control unit, typically about $175 (see [Aquanta Smart Electric Water Heater Controller](https://www.nysegsmartsolutions.com/Water-Fixtures/I-AQCAG100E-01-XXXX-XXXX-V1.html?srsltid=AfmBOoo--7Idu156g5c0j01oWowfjP4G50-wJW0ENwo3sZHoE7iQsvuL)). 
<li> <b> Thermal Capacitance </b> (kWh/°C) — Thermal capacitance of the water tank. Must be between 0.2 and 2.5 with exactly one decimal digit.  
<li> <b> Thermal Resistance </b> (°C/kW) — Thermal resistance of the water tank. Must be between 1.5 and 140.  
<li> <b> Coefficient of Performance </b> — Coefficient of performance for the water heater. Must be between 1 and 3.5 
<li> <b> Temperature Setpoint </b> (°C) — Target temperature for the tank, set at the thermostat. Must be between 1.7 and 54.  
<li> <b> Temperature Deadband </b> (°C) — Deadband around the setpoint; avoids excessive cycling of heat pump. Must be between 0.125 and 2.  
</ul> 

#### Water Heater
<ul> 
<li> <b> Enable Water Heater? </b> (Yes/No) — If yes, model will run with a home water heater.  
<li> <b> Rated Power </b> (kW) — Maximum input power of the water heater. Must be a positive rational number between 0.1 and 7.2.  
<li> <b> Retrofit Cost </b> (\$) — Cost to equip water heater to respond to utility load control signals. E.g. for a virtual power plant program, this would be the cost of installing a Wi-Fi enabled water heater control unit, typically about \$175 (see [Aquanta Smart Electric Water Heater Controller](https://www.nysegsmartsolutions.com/Water-Fixtures/I-AQCAG100E-01-XXXX-XXXX-V1.html?srsltid=AfmBOoo--7Idu156g5c0j01oWowfjP4G50-wJW0ENwo3sZHoE7iQsvuL)). 
<li> <b> Thermal Capacitance </b> (kWh/°C) — Thermal capacitance of the water tank. Must be between 0.2 and 2.5 with exactly one decimal digit.  
<li> <b> Thermal Resistance </b> (°C/kW) — Thermal resistance of the water tank. Must be between 1.5 and 140.  
<li> <b> Coefficient of Performance </b> — Coefficient of performance for the water heater. Must be between 1 and 3.5 
<li> <b> Temperature Setpoint </b> (°C) — Target temperature for the tank, set at the thermostat. Must be between 1.7 and 54.  
<li> <b> Temperature Deadband </b> (°C) — Deadband around the setpoint; avoids excessive cycling of heat pump. Must be between 0.125 and 2.  
</ul> 

## Model Results
(Descriptions of model outputs and how to interpret them in context of the model use case(s).)

The chosen color schemes used for these plots are based on the following guide for color-blind friendly color schemes: [2022 NCEAS Science Communication Resource Corner by Alexandra Phillips](https://www.nceas.ucsb.edu/sites/default/files/2022-06/Colorblind%20Safe%20Color%20Schemes.pdf)

### Plot: DER dispatch schedule with new BESS

### Plot: DER Serving Load Overview (using REopt)

### Table: Monthly Cost Comparison

### Plot: Cash Flow Projection

## References
<a id=“1”>[1]</a> These values were based on the reported values from NRECA’s [Weekly Fuel Price Watch](https://www.electric.coop/weekly-fuel-price-watch) in March 2025.

<a id=“2”>[2]</a> 
Thermal Efficiency of Propane fuel can range [from 25-34\%.](https://www.researchgate.net/figure/a-Comparisons-between-effective-efficiency-for-Gasoline-and-Propane-for-various_fig18_263874565) Figure 10 of this research article shows the effective thermal efficiencies for various engine speeds, specifically for propane and gasoline. The efficiency ranges from 25-34\% for propane, and 28-33\% for gasoline.

<a id=“3”>[3]</a> 
[The Efficiency of Diesel Generators: A Comprehensive Analysis](https://www.ourmechanicalcenter.com/archives/12117). This resource claims that the thermal efficiency range is 20-30\% for gasoline fuel and 35-45\% for diesel fuel.

<a id=“4”>[4]</a> 
Thermal Efficiency of Gasoline fuel can range [Sustainable Maintenance: How Does Generator Efficiency Vary Across Fuel Types?](https://www.sustainablemaintainance.com/2025/02/how-does-generator-efficiency-vary.html) This resource claims that the thermal efficiencies are 20-30\% for gasoline fuel, 25-35\% for natural gas fuel, 25-30\% for propane fuel, and 30-40\% for diesel fuel. 

<a id=“5”>[5]</a> 
See [Enbrighten 125-Volt-1-Outlet Indoor Smart Plug](https://www.lowes.com/pd/Enbrighten-125-Volt-1-Outlet-Indoor-Smart-Plug/1003202046) About \$13 in April 2025. 



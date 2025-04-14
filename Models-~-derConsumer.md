omf.models.derConsumer is a new model currently under development. Check back in the coming months for updates!


# Introduction
(Describes the purpose of the model and the use cases it was developed to address.)

The derConsumer model evaluates the financial costs of controlling behind-the-meter distributed energy resources (DERs) at the residential level using the National Renewable Energy Laboratory (NREL) Renewable Energy Optimization Tool (REopt) and the OMF virtual battery dispatch module (vbatDispatch).

The estimated runtime of the model (for the first time; including building and compiling the REopt Julia system image) is about 8.5 minutes for MacOS running with an Apple M2 cpu. On a Windows machine, building the REopt Julia system image can take about 1.5 hours. Fortunately, after this initial run the model should compile much faster (on the order of 30 seconds for the same MacOS system). 
 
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
* <b> Analysis Period </b> (years) —  The length of time to use for the financial analysis calculation.

### Financial Inputs
* <b> Demand Charge Cost </b> ($/kW) — 
* <b> Energy Cost </b> ($/kWh) — 
* <b> Financial Projection Length </b> (years) — 
* <b> Discount Rate </b> (%) — 
* <b> URDB Label </b> (string) —  The string of letters and numbers found at the end of the URDB Rate URL. For example, https://openei.org/apps/IURDB/rate/view/5b75cfe95457a3454faf0aea would yield the URDB label 5b75cfe95457a3454faf0aea.
* <b> Energy Compensation Rate </b> ($/kWh) —  The dollar amount per kWh compensated to the member-consumer for their DER usage (e.g. PV net metering).
* <b> Subsidy Amount </b> ($) —  The total up-front subsidy amount for the duration of the whole analysis (e.g. a $50 subsidy given to member-consumers for enrolling a smart thermostat with the utility).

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

### Fossil Fuel Generator
* <b> Diesel Generator </b> (Yes/No) —  Include Diesel Generator in analysis or not.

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
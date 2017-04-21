### Introduction

The storageArbitrage model calculates the costs and benefits of using energy storage to buy energy in times of low prices and sell that energy at times of high prices.

### Walkthrough

The model requires the energy storage system’s technical specifications and cost, market characteristics (Demand Charge and Electricity Cost), and Price curve data for one year in a .csv file.

##### Demand File CSV Format

The demand file must be a comma separated value file (.csv). Microsoft Excel can output this format. It must have 2 columns named "timestamp" and "power". The timestamp values must be **ISO-8601** formatted values. The power values must be integer substation demand measurements in **kW**. The time stamps must be a full year of data with measurements every 1 hour. The result should be 8761 rows.

An example of a valid .csv:
```csv
timestamp,power
01/01/2013 00:00:00,1981
01/01/2013 01:00:00,1903
01/01/2013 02:00:00,1917
...
12/31/2013 22:00:00,2436
12/31/2013 23:00:00,2280
```

If you would like to just try out the model, [an example demand file is available here](./images/demandExampleWinterPeak.csv).

#### Price Curve CSV Format

The price curve file must be a comma seperated value file (.csv). Microsoft Excel can output this format. It must have 2 columns named "timestamp" and "price". The timestamp values must be **ISO-8601** formatted values. The price values must be decimals representing dollar price per kWh (15 cents per kWh would be 0.15). The time stamps must be a full year of data with measurements every 1 hour. The result should be 8761 rows.

An example of a valid .csv:
```csv
timestamp,power
01/01/2013 00:00:00,0.15
01/01/2013 01:00:00,0.16
01/01/2013 02:00:00,0.16
...
12/31/2013 22:00:00,0.20
12/31/2013 23:00:00,0.17
```

## Model Results

**Monthly Cost Comparison**- Shows for each month how much demand is reduced by using the battery and the total savings from this reduction.  Uses this information to calculate Net Present Value (NPV) and Simple Payback Period (SPP) for the length for the total length of the project.


**Demand Before and After Storage** is a graph showing the system’s demand with and without the energy storage system operating.


**Cash Flow** is a visual reference for the value of the ESS.   The net benefits are calculated on an annual basis while the cumulative return takes into account the entire lifetime of the system.

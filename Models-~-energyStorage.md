### Introduction

omf.energyStorage calculates the maximum possible demand cost reductions achievable by a distribution utility deploying energy storage.

### Demand File CSV Format

The demand file must be a comma separated value file (.csv). Microsoft Excel can output this format. It must have 2 columns named "timestamp" and "power". The timestamp values must be ISO-8601 formatted values. The power values must be integer substation demand measurements in kW. The time stamps must be a full year of data with measurements every 1 hour. The result should be 8761 rows.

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
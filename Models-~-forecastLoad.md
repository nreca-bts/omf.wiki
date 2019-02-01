### Introduction

The Hourly Day Of Week Forecasting (shortened loadForecast) model takes the forecasted temperature, time, and day of week, to do a linear regression for the last four weeks to predict the next week's demand.

### Walkthrough
The model requires a .csv file containing historical demand and temperature as well as upper and lower bounds which are set as constraints to limit highly unlikely projected values.

##### Demand and Temp Curve File CSV Format
This file is a .csv file with 8760 hourly demand values in kW in the first single column and temperature in Celsius in the second Do not add a column title.

An example of a valid .csv:
```csv
1981,9.5
1903,10.2
1917,10.9
...
2436,7.6
2280,5.9
```
##### Lower and Upper Bounds
For certain specific edge cases this forecasting method does not work. In these cases the projected values sometimes exceed the historical peak by two times or are very low. To maintain this erroneous behavior, users can set upper and lower bounds where all of the values outside of those bounds will be set to 0.

### Model Results
**Data Forecasted Plot** -
This plot shows a year long graph of the actual data that the user input and in blue the forecasted data.

![hdowf_outputs](images/hdowf.JPG)

**Mean Absolute Error (MAE)** -
This metric is shown to indicate what the error is throughout the year. Note: The hours for which the forecasted demand is set to 0 are included in this calculation.
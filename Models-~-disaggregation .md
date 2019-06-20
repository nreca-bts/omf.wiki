_Note: reference images coming soon_

# Overview
The Disaggregation model breaks down provided power consumptions data from a given meter into the constituent appliances. This models relies on traiing data to make accurate predicitons and returns both an overall appliance level disaggreagation and a disaggregation over time.

# Model Inputs 
The inputs to the model are related to the training and test sets, as well as the algorithm to use for the analysis

![inputs1](./images/disaggregation_modelInput1.png)
![inputs2](./images/disaggregation_modelInput2.png)
 
**Training/Test Dataset:** The model currently supports the REDD low frequency datasets as well as the ability to upload user provided data. The training dataset is used to determine which appliances the test set will be disaggregated into, as well as to extract patterns of aplliance level consumption. If the REDD dataset is selected, the user will be further prompted to selected the building in the dataset with respect to which the analysis will be performed. If the user decides to provide their own data, they will be prompted to upload a csv. The format of the csv is as follows:

- The first row contains sapling frequecy fo the data, i.e. the number of secs between datapoints
- each subsequent row contains a timestamp in 'yyyy-mm-dd HH:MM:SS' format followed by a comma, followed by the meter reading in watts
- in the training csv, the meter reading should followed by a comma and then the name of the appliance that the given reading corresponds too
- if multiple appliance were used at a given time point, each appliance should be listed on a separate row with it meter reading and the time of occurance even if the time of occurance is shared with another appliance

# Model Outputs

![disagg pie chart](./images/disaggregation_pieChart.png)

**Disaggregation Overview:** An appliance level breakdown for the entire time period of interest is provided. This output shows appliance usage in sorted order and informs the user on the percent of consumption that each appliance contributes

![training data](./images/disaggregation_training.png)

**Training Data, Top 5 appliances:** A visualization of the top five appliances in the training data with regards to power consumption over the given time period

![test data](./images/disaggregation_test.png)

**Test Data:** A visualization of the provided test data as well as the total predicted power consumption (sum of the power consumtion across all appliances). These two value are not always the same because the disaggregation is an approximation largely dependent on the fidelity of the training data.

![disaggregation](./images/disaggregation_timeSeries.png)

**Disaggregation:** A visualization of the predicted appliance use pattern during the provided time period. This is the data that is summed to provided the total predicted consumption value for the **Test data** output
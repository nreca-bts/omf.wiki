## Introduction

The outageCost model takes in a feeder system and a csv file containing outage data, then computes the SAIDI/SAIFI/MAIFI metrics of the system and graphs a leaflet map and outage timeline to better illustrate the fault data.

## Walkthrough

The model takes in a feeder system in the form of a .omd file. It also takes in a set of outage data in the form of a .csv file. The outage data must contain the following columns and format for each column:

Start - the time a fault begins, must be in the format: YYYY-MM-DD HH:mm:ss (ex: 2000-11-16 16:15:00)

Finish - the time a fault ends, must be in the format: YYYY-MM-DD HH:mm:ss (ex: 2000-11-16 16:15:00)

Location - the location a fault occurs, must be in the format: latitude longitude (ex: -103.64543643634 90.345534636436)

Meters Affected - a list of the meters affected by the fault, must be in the format: meter1 meter2 meter3... (ex: 3 64 2 65)

Cause - the cause of the fault, must be in the format of a string (ex: bird)

The 'Sustained Outage Threshold' is the minimum length (in seconds)  of an outage for it to be considered a sustained outage. Every sustained outage is considered in the outage cost calculation and SAIDI/SAIFI metrics. Every temporary outage (occurring for a time below this threshold) is considered as a part of the MAIFI metric. The 'Number of Customers' is the total number of meters in the feeder system being considered.

## Model Results

Reliability Metrics - Shows the calculated SAIDI/SAIFI/MAIFI/CAIDI/ASAI values.

![metrics](https://user-images.githubusercontent.com/54141633/63953205-e6cd8800-ca4e-11e9-9e18-96871473508c.png)

Outage Timeline - Bar graph timeline showing all the faults generated over the period of a year for the system, based on the input data.

![outage timeline](https://user-images.githubusercontent.com/54141633/63953312-1bd9da80-ca4f-11e9-87ef-2977a0bd0750.png)

Outage Map - Leaflet map showing the feeder system and faults that occurred over the year. A popup demonstrates all the information regarding the fault.

![leaflet map](https://user-images.githubusercontent.com/54141633/63953518-783cfa00-ca4f-11e9-9a9c-9ba43501835a.png)
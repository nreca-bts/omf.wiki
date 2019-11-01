## Introduction

The outageCost model takes in a feeder system and a .csv file containing outage data, then computes the SAIDI/SAIFI/MAIFI metrics of the system and graphs an outage timeline to better illustrate the fault data. It then can create a set of random faults from this outage data and graph a leaflet map of the original data, the new data, or both.

## Walkthrough

The model takes in a feeder system in the form of a .omd file. It also takes in a set of outage data in the form of a .csv file. The outage data must contain the following columns and format for each column:

Start - the time a fault begins, must be in the format: YYYY-MM-DD HH:mm:ss (ex: 2000-11-16 16:15:00)

Finish - the time a fault ends, must be in the format: YYYY-MM-DD HH:mm:ss (ex: 2000-11-16 16:15:00)

Location - the location a fault occurs, must be in the format: latitude longitude (ex: -103.64543643634 90.345534636436)

Cause - the cause of the fault, must be in the format of a string (ex: bird)

(optional) Meters Affected - a list of the meters affected by the fault, must be in the format: meter1 meter2 meter3... (ex: 3 64 2 65)

(optional) Fault Type - the type of fault induced (ex: TLG)

(optional) Component Type - the component affected by the fault (ex: overhead_line)

The 'Data to be Graphed' input dictates whether all faults (both original and newly generated) will be graphed on the leaflet map, or if only the old or only the new faults will be graphed.

'Sustained Outage Threshold' is the minimum length (in seconds)  of an outage for it to be considered a sustained outage. Every sustained outage is considered in the outage cost calculation and SAIDI/SAIFI metrics. Every temporary outage (occurring for a time below this threshold) is considered as a part of the MAIFI metric. The 'Number of Customers' is the total number of meters in the feeder system being considered.

It is possible to filter the data shown on the leaflet map with the other 'Filter' inputs, limiting things like cause, component type, fault type, time in which the fault occurs, duration of the fault, and the number of meters affected. These filters are all inputs for the model.

## Synthetic Fault Generation

The model is capable of generating a new set of outage data that is derived statistically from the input outages. This allows for generating statistics and performing engineering analysis with larger test sets.

The 'Generate Faults?' input dictates whether or not a new set of faults will be generated with the set of input data from the .csv file. This input also dictates whether the simple method will be used, in which locations of new faults will be generated from the set of pre-existing fault locations, or the lattice method will be used, in which the 2-dimensional space the feeder system occupies is split up into an NxN grid, allowing for many more potential locations depending on the size of N.

The 'Number of Grid Lines' input is the number of grid lines to be used in the lattice method. Note: the larger the input, the more possibilities for locations of new faults, but the more time the model will take to run. The "Number of Nearest Neighbors' input is also used by the lattice method to generate new fault data. This argument dictates how many of the closest faults around the selected position in the grid should be considered when constructing a heat map for how frequently this position will occur (relative to other positions in the grid). If this number is small, few outages are needed to be considered a trend; if this number is large, many outages are needed to classify as a trend. The 'Number of Faults Generated' argument specifies how many new faults will be generated.

The 'Duration Distribution Generator' option determines how to find a distribution to generate new durations. 

## Model Results

Reliability Metrics - Shows the calculated SAIDI/SAIFI/MAIFI/CAIDI/ASAI values.

![metrics](https://user-images.githubusercontent.com/54141633/63953205-e6cd8800-ca4e-11e9-9e18-96871473508c.png)

Outage Timeline - Bar graph timeline showing all the faults generated over the period of a year for the system, based on the input data.

![outage timeline](https://user-images.githubusercontent.com/54141633/63953312-1bd9da80-ca4f-11e9-87ef-2977a0bd0750.png)

Outage Map - Leaflet map showing the feeder system and faults that occurred over the year. A popup demonstrates all the information regarding the fault. Old faults that are taken directly from the input .csv file are blue on the map, where new faults generated from the input data are red.

![leaflet map](https://user-images.githubusercontent.com/54141633/67285009-b9c4b100-f4a4-11e9-9ccc-6155a90d3af0.png)
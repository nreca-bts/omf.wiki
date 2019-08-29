## Introduction

The smartSwitching model takes in a feeder system and the line location for a new recloser to be added, then compares the expected outage costs and SAIDI/SAIFI/MAIFI metrics of the system without the recloser to  the system with the recloser. The model makes use of the reliability module in GridLAB-D and bases the outage cost calculation on customer  cost, restoration cost, and hardware cost.

## Walkthrough

The model takes in a feeder system in the form of a .glm file. Random faults will be generated over the period of a year on lines 'Line for Faults' and the additional recloser will be added in 'Recloser Location.' The 'Failure Distribution' and  'Restoration Distribution' inputs as well as the associated parameters and 'Maximum Fault Length' determine the probability distributions with  which faults are generated and how long each fault occurs. For more  information, see the Reliability Module Wiki. For the calculation of the outage cost, the user must provide the input 'KWH Cost' which is used to calculate customer cost, 'Restoration Cost' (in the form of dollars per hour) which is used to calculate restoration cost, and  'Average Hardware Cost' which is used to find the overall hardware cost. The 'Simulation Start Time' is the date and time at which the simulation is run. 'Fault Type' specifies the type of fault which will occur on the designated line type. The 'Sustained Outage Threshold' is the minimum length (in seconds)  of an outage for it to be considered a sustained outage. Every sustained outage is considered in the outage cost calculation and SAIDI/SAIFI metrics. Every temporary outage (occurring for a time below this threshold) is considered as a part of the MAIFI metric.

## Model Results

Recloser Diagram - A diagram showing the feeder system with the recloser highlighted as hot pink.

![feeder chart](https://user-images.githubusercontent.com/54141633/63951420-b6d0b580-ca4b-11e9-9820-6e66a80b37a2.png)

Outage Cost Comparison - Shows the initial outage cost (with data generated from the system without the recloser) and the final outage cost (with data generated from the system with the recloser). It also shows the initial and final customer costs, restoration costs, and hardware costs.

![](images/smartSwitching.image6.png)

Change in SAIDI/SAIFI and MAIFI Values - Chart comparing SAIDI/SAIFI/MAIFI metrics on the system with and without the recloser, taking into account the Sustained Outage Threshold (user input).

![](images/smartSwitching.image5.png)

Outage Distribution Data - Graphical representations of the distributions used to generate the random faults. The independent variable is seconds until a given event (the fault or restoration) occurs, and the dependent variable is the probability distribution function associated with each event.

![](distributions.png)

Outage Timeline Without Recloser - GANTT timeline showing all the faults generated over the period of a year for the system without the additional.

![](images/smartSwitching.image1.png)

Outage Timeline With Recloser - GANTT timeline showing all the faults generated over the period of a year for the system with the additional recloser.

![](images/smartSwitching.image4.png)
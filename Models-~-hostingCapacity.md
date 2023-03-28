### Introduction

The hostingCapacity model calculates hosting capacity for DERs at the input meter data. Two methods are available: a traditional circuit-based option, and a data-driven option that only requires meter data.

### Walkthrough

Meter Data: Input file in a .csv format including meter data <br />
Algorithm: sandia1, sandia2
Circuit (Optional): <br />

### Meter Data input CSV file format

[busname, datetime, volts reading, kwWatts reading, kVAR reading, _latitude, _longitude_, _service_tx_name_, _phase count_]
_Input columns italicized are optional_

busname: any string <br />
datetime: YYYY-MM-DDTHH:mmZ <br />
volts reading: any float/decimal, must be actual not PU <br />
kW reading: any float, avg over the measurement interval <br />
kVAR reading: any float, avg over the measurement interval <br />
latitude: any float <br />
longitude: any float <br />
service_tx_name: any string <br />
phase_count: "1" or "3" <br />

### Example of .csv input file:
...
bus1,2019-01-01T00:00Z,124.8201353,3.907200098,0.712799966
bus1,2019-01-01T00:15Z,124.589564,4.658400059,0.686399996
bus1,2019-01-01T00:30Z,124.6299914,4.963200092,1.051200032
...

### Outputs:

TBD.

### Background on Hosting Capacity Methods

Solar photovoltaic (PV) system costs are now dominated by non-hardware or “soft” costs (e.g., customer acquisition, permitting, and interconnection costs). Public-facing hosting capacity (HC) maps have been key factors to reducing solar soft costs; HC maps, like the example in Figure 1, are visual representations of the maximum amount of solar that can be installed at various locations without adverse effects on the distribution network (i.e., locational HC). These maps can enable streamlined interconnection processes and direct access to siting and permitting data for stakeholders and decision-makers.

| <img width="1000" alt="image" src="https://user-images.githubusercontent.com/2131438/228268356-d9c5dc60-decd-4444-addc-2ac49e02840c.png"> |
|:--:| 
| *Figure 1. Public-facing HCA map example* |

However, hosting capacity analysis (HCA) must be performed to generate the data for these maps. Conventional model-based HCA methods are time-consuming and computationally intensive, making them impractical for many utilities and co-ops; they require iterative simulations on detailed distribution system models with long computation times. The accuracy of the HC solution is dependent upon the accuracy of the models, which are prone to errors because they require highly detailed information about many different components and are typically created and maintained manually. Some examples of the various inputs required for a typical distribution network model are shown in Figure 2. 

| <img width="1000" alt="image" src="https://user-images.githubusercontent.com/2131438/228268904-b2629a9c-663e-4b99-ace2-f05a4b37a565.png"> |
|:--:| 
| *Figure 2. Requirements for conventional model-based HCA* |

Once the model has been created, the locational hosting capacity analysis is conducted by placing a PV system at a specific location in the model and iteratively increasing its size to determine the largest PV system that can be installed at that location without violating any operational constraints. Once the HC for that location has been calculated, the process is repeated at each location in the model. This type of locational HCA is helpful to streamline interconnection requests by determining ahead of time the maximum PV installation size for each potential location. Note that any time the system changes (e.g., due to equipment upgrades or new PV installations) the analysis would have to be re-run. Given the high computational burden, most HC maps are updated very infrequently (often just once or twice per year). Aside from being time consuming, conventional model-based HCA is highly sensitive to modeling errors.

### Model-free HCA Approach

An overview of the model-free HCA approach is shown in Figure 3. First, smart meter data from a potential PV location is passed into the model-free HCA tool. Next, data-driven algorithms are applied to calculate HC subject to voltage and thermal constraints, and an HC map can be generated and updated for that location. This process can then be repeated for all locations with smart meter data available to fill out the HC map.

| <img width="1000" alt="image" src="https://user-images.githubusercontent.com/2131438/228269114-7dc2b57a-06b6-4090-88ef-2e164d5a3c2d.png"> |
|:--:| 
| *Figure 3. Model-free HCA overview* |

This approach has many advantages over conventional model-based HCA methods: 1) it does not require any grid models or power flow simulations, so it is much faster, 2) any changes to the distribution network are inherently captured in the smart meter data, meaning it is robust to phase changes, network upgrades, etc. without user intervention, 3) it captures low-voltage secondary network characteristics, which are often missing or over-simplified in utility models.  The reduced computational burden also means that HC maps can be updated more frequently to keep pace with increasing levels of interconnection requests, making it useful for streamlining behind-the-meter (BTM) PV interconnection requests. For example, model-free HCA results can be used as a screening method to fast-track approvals or flag locations that require more analysis.

The input and output requirements of the model-free algorithms are summarized in Figure 4. It is assumed that no distribution system model or topology information is known. Previously developed algorithms to determine customer phasing, transformer groupings, and secondary network information may be leveraged. Note that the MoHCA algorithms are only able to assess local impacts of the interconnection. Impacts on substation equipment, the transmission system, or on protection are outside the scope of this project. All results from MoHCA algorithms will be compared to conventional model-based HCA results for the same datasets.

| <img width="1000" alt="image" src="https://user-images.githubusercontent.com/2131438/228269250-475e818c-96d8-4edb-bdd6-4c6264a777b2.png"> |
|:--:| 
| *Figure 4. MOHCA inputs and outputs.* |

### Goal of This Model

The MoHCA algorithms will be demonstrated on actual utility data and incorporated into an Open Modeling Framework (OMF) application available at [www.OMF.coop](http://www.omf.coop/). OMF is a free and open-source web modeling platform that allows utility access to advanced algorithms and tools via graphical interface; 100+ utilities are currently active on the platform. The algorithms will also be available as a simple python package (called Mocha_cl) with a command line interface, hosted on Github.

| <img width="1000" alt="image" src="https://user-images.githubusercontent.com/2131438/228269505-e574c183-195d-44ac-a7db-8ca0d5e086f0.png"> |
|:--:| 
| *Figure 5. Examples of the OMF application and the open-source command line application.* |

### Algorithm Updates and Publications

#### “Improving Behind-the-Meter PV Impact Studies with Data-Driven Modeling and Analysis” [1]

This work showcases the vulnerability of model-based HC results to modeling errors, and highlights the potential improvements associated with data-driven analyses. The impacts of common modeling errors like incorrect customer phase labels or customer-transformer groupings were mostly local, affecting the HC results of nearby locations. Other modeling errors like incorrect parameters for voltage regulation equipment or simplified models of low-voltage secondary networks affected the HC results across the entire feeder. 

| <img width="1000" alt="image" src="https://user-images.githubusercontent.com/2131438/228269895-b3e5c036-1ac8-4d1b-8869-1a55d8c74586.png"> |
|:--:| 
| *Figure 6. Change in HC results due to different model error scenarios.* |

#### “Conditions for Estimation of Sensitivities of Voltage Magnitudes to Complex Power Injections” [2]

Before the voltage-constrained HC can be determined, the voltage sensitivity to changes in real and reactive power at a given location must be understood. This work paper expands on the theoretical basis and algorithms for analyzing sensitivity matrices relating voltage magnitudes to active and reactive power injections. 

| <img width="1000" alt="image" src="https://user-images.githubusercontent.com/2131438/228270071-9327af3e-f55d-4633-9fb5-80da9b8815a4.png"> |
|:--:| 
| *Figure 7. Net reactive and active power injections as parameterized functions of the power factor.* |

#### “Calculating PV Hosting Capacity in Low-Voltage Secondary Networks Using Only Smart Meter Data” [3]

This paper presents a linear-regression based algorithm for calculating the voltage-constrained HC using smart meter data. A surface fit was applied to determine the coefficients of real and reactive power changes, which informed an extrapolation step that calculated the maximum PV injections. This algorithm was tested on two different smart meter datasets and was within 0.3 kW of the model-based HC results, on average.

| <img width="1000" alt="image" src="https://user-images.githubusercontent.com/2131438/228270226-ce4631b1-e5dc-4718-80c3-88528a366252.png"> |
|:--:| 
| *Figure 8. Model-free regression-based HC results compared to model-based results.* |

#### “Predicting Voltage Changes of Low-Voltage Secondary Networks Using Deep Neural Networks” [4]

In this work, a deep neural network (DNN) was trained to predict ∆V given ∆P and ∆Q. After training, the DNN was used to predict voltage impacts of PV injections to calculate V-HC. Two versions of the algorithm were developed (depending on whether customer-transformer groupings are known) and evaluated on two different test circuits. Overall, the DNN approach worked well on the smaller, less complex test cases, but struggled as the size of the feeder and the complexity increased.

| <img width="337" alt="image" src="https://user-images.githubusercontent.com/2131438/228270417-46a53210-88ba-4458-8071-38114358354c.png"> |
|:--:| 
| *Figure 9. DNN-based V-HC algorithm.* |

#### “A Model-free Approach for Estimating Service Transformer Capacity Using Residential Smart Meter Data” [5] (pending publication)

Before the thermal-constrained HC can be calculated for a specific location, the rating of the service transformer supplying it must be determined. This work adapts parameter estimation techniques to determine the impedance values of two nearby service transformers and then converts those to capacity ratings using a look-up table of known values. Since the topology information is unknown, geographic distance is used as a proxy for electrical distance, and multiples estimates are calculated for the same target transformer using a pair-wise estimation approach from each nearby transformer. Averaging these estimates resulted in 584/591 correct capacity predictions (988.82% accuracy).

| <img width="500" alt="image" src="https://user-images.githubusercontent.com/2131438/228270564-d049f5cb-3054-4309-9fe0-3b2ef8fc7e5b.png"> |
|:--:| 
| *Figure 10. Example of nearby service transformers used to estimate the impedance of the target transformer. * |

### References


1. J. A. Azzolini et al., "Improving Behind-the-Meter PV Impact Studies with Data-Driven Modeling and Analysis," in 2022 IEEE 49th Photovoltaics Specialists Conference (PVSC), 2022. Available: https://www.researchgate.net/publication/361172380_Improving_Behind-the-Meter_PV_Impact_Studies_with_Data-Driven_Modeling_and_Analysis
2. S. Talkington, D. Turizo, S. Grijalva, J. Fernandez, and D. K. Molzahn, "Conditions for Estimation of Sensitivities of Voltage Magnitudes to Complex Power Injections," IEEE Transactions on Power Systems, 2023. doi: 10.1109/TPWRS.2023.3237505. Available: https://ieeexplore.ieee.org/document/10018530
3. J. A. Azzolini, M. J. Reno, J. Yusuf, S. Talkington, and S. Grijalva, "Calculating PV Hosting Capacity in Low-Voltage Secondary Networks Using Only Smart Meter Data," in IEEE Innovative Smart Grid Technologies (ISGT) North America, 2023. doi: 10.1109/ISGT51731.2023.10066372. Available: https://www.researchgate.net/publication/367078155_Calculating_PV_Hosting_Capacity_in_Low-Voltage_Secondary_Networks_Using_Only_Smart_Meter_Data
4. J. Yusuf, J. A. Azzolini, and M. J. Reno, "Predicting Voltage Changes of Low-Voltage Secondary Networks Using Deep Neural Networks," in IEEE Power and Energy Conference at Illinois (PECI), 2023. Available: https://www.researchgate.net/publication/368982378_Predicting_Voltage_Changes_in_Low-Voltage_Secondary_Networks_using_Deep_Neural_Networks
5. J. A. Azzolini, M. J. Reno, and J. Yusuf, "A Model-free Approach for Estimating Service Transformer Capacity Using Residential Smart Meter Data," in IEEE Photovoltaic Specialists Conference (PVSC), 2023. 

### About Sandia

Sandia National Laboratories is a multimission laboratory managed and operated by National Technology & Engineering Solutions of Sandia, LLC, a wholly owned subsidiary of Honeywell International Inc., for the U.S. Department of Energy’s National Nuclear Security Administration under contract DE-NA0003525.
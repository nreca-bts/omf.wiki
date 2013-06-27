Next Steps:
•	Flesh out beginning more, explain the start screen
•	Give a blurb about the OMF, what does it do, and why is it important: “Tool for simulating power systems behavior in order to provide a cost benefit analysis of potential additions”
•	Give the length of time it takes, mention that it’s a free service
•	Work on feeder editor explanation
•	Later start using omf.coop

OMF Walkthrough

This walkthrough is designed to help a first time user navigate the Open Modeling Framework (OMF) designed by CRN.  The OMF is a tool for simulating power systems behavior in order to provide a cost benefit analysis of potential technologies.  For example, the OMF could be used to model how the addition of 15% solar generation on a typical feeder will affect your operations.  Reports output by the model include feeder power consumption, power flow, monetization, climate, and several others.  Once an analysis is set-up they typically take anywhere from 10 minutes to 10 hours to run depending on the computational complexity of the analysis.

System Requirements:  The OMF is compatible with Chrome and Safari, there are no computing requirements as the model is run off-site.

To begin select New Analysis on the bottom left of the screen


On the next screen you will be presented with options to create your simulation.  
 
Analysis Name is the main title of the simulation that will appear on the home screen.
Simulation Length is used to determine over what period the model will run.  Typically models are set to simulate a year to accumulate significant data.
Simulation Start Date is used to test daily and seasonal effects on the model. 
Add Study allows the user to select which models they want to use.  Currently the options are Grid Lab D, NREL swh (Solar Water Heater), and pvwatts.  Typically at least two study models are selected to allow one to be used as a control.
Add Report allows the user to select different output from the model, such as climate data, energy use, or cost of a system.

To continue the analysis fill in the 3 empty fields and add two gridlabd studies:
Study Type is a fixed field and cannot be changed.
Study Name should be given an appropriate name according to what is being modeled.  One study is usually the Control and the other reflects the nature of the test.
The Feeder is one of the most important aspects of the model.  It can be changed to represent different possible configurations of grid layouts, generation sources, or grid technologies.  Several pre-made template feeder systems are available for use and they can be easily edited using an interface that will be discussed later .
Location controls some of the climate variables that will be input to the system.  For most analyses the location should be kept the same for both studies to make them more comparable.

In the example below the variable being tested is the effect of housed wind on a typical feeder in California over the course of a year.






The next step is to add studies to the analysis for the final report.  Reports are added by clicking on the Add Report button at the top left of the page.
 
Reports are added to the center of the analysis and most do not require user input (though some such as Monetization do).

Once all appropriate reports have been added, double check that all inputs for the analysis are correct and then click Save Analysis in the bottom left corner.

The analysis will now appear on the main page with the Status preRun.  To run the analysis, click the action button in the far right column and select run.  The analysis status will change to running until the simulation is complete, at which point it will read postRun.  The action button will now have a new command View Reports.  Additionally there are actions delete to remove the analysis and duplicate to copy the analysis and allow editing.

The final step is to run the analysis and wait for the results to process.  Once the analysis is done the Action  bar will re-appear on the right side.  Click it and go to View Results to see the output.

 

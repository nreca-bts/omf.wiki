### Introduction
This model enables users to pull weather data at an hourly resolution for an entire year from two sets. The first set is NOAA's USCRN. The second is from Iowa State University's Iowa Environmental Mesonet. By selecting the set, year, station, and parameter, users can pull that information, obtain the validity of the data and download a .csv file based on their inputs.

### Walkthrough
There are four parameters required to run this model. The first is a drop down list of the source, USCRN or ASOS. Each source has a difference set of stations and available data. The second is the station, choose the correct station option based on your desired source. For ASOS you need to get an ICAO code, this [website](http://www.avcodes.co.uk/aptcodesearch.asp) can help you find a code. Note: For Airports in the US do not include the first letter (K), for all other countries leave the first letter. The third is the year, the year cannot be the current one. The fourth parameter is the weather parameter, again choose the correct option based on your desired data source. 

Note: there may not be any data available for certain years, stations, or weather parameters. If this is the case try a different parameter, nearby station, year, or source to find data close to what you are looking for.

### Useful Links
* Iowa State University's Iowa Environmental [Mesonet](https://mesonet.agron.iastate.edu/request/download.phtml?network=MD_ASOS)
* NOAA's USCRN hourly [dataset](https://www1.ncdc.noaa.gov/pub/data/uscrn/products/hourly02/) and [readme](https://www1.ncdc.noaa.gov/pub/data/uscrn/products/hourly02/README.txt)
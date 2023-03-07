### Introduction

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


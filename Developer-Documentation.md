## Getting Started

Prerequisites include Python 2.7, and all the python library versions listed in [requirements.txt](https://github.com/dpinney/omf/blob/master/requirements.txt).

### Windows Installation Instructions
1. Install the [32-bit version of Python 2.7](http://www.python.org/getit/).
2. Install [pip python package manager](http://www.pip-installer.org/en/latest/).
3. Install [Gridlab-D version 3.0](http://sourceforge.net/projects/gridlab-d/files/gridlab-d/Last%20stable%20release/), the [MS VCPP Library](http://www.microsoft.com/en-us/download/details.aspx?id=30679#) and  [NREL SAM](https://sam.nrel.gov/content/downloads).
4. Download and unpack the [source archive](https://github.com/dpinney/omf/zipball/master).
5. In the source directory, ``pip install -r requirements.txt``
6. Execute ``python web.py``, which will start the server at localhost:5001.

### Linux Installation Instructions

1. Start a machine with the Debian Wheezy bare bones install. The following might also work for other distributions.
2. ``apt-get install git ssh ntp ntpdate libxerces-c28 libcppunit-1.12-1.``
3. Install [Gridlab-D version 3.0](http://sourceforge.net/projects/gridlab-d/files/gridlab-d/Last%20stable%20release/) and  [NREL SAM](https://sam.nrel.gov/content/downloads).
4. ``git clone https://github.com/dpinney/omf.git``
5. In the source directory, ``pip install -r requirements.txt``
6. Execute ``python web.py``, which will start the testing server at localhost:5001.

## Library Overview
**/omf/calibration/** - Code for calibrating load models on feeders to SCADA data.

**/omf/data/** - All the OMF data used for testing. Feeders, users, weather, saved model results, etc., etc. In the omf.coop production system, this data is kept on a database. Each data objects is a json file.

**/omf/reports/** - Each report takes model output data and turn it into charts and graphs. The html files are templates for rendering via the matching .py.

**/omf/running/** - Directory for writing temporary files that processes need. When we run Gridlab, for example, each run gets its own directory in here. After the execution is complete, if there are no errors, we persist the results we need to disk/database and then delete the working directory.

**/omf/scratch/** - Prototypes and tests for future development.

**/omf/solvers/** - Python libraries to execute different models. As on 1 Jan 2014 includes NREL's SAM and Gridlab-D. We also keep binaries for the models in here so we know exactly what code we executed to get what results.

**/omf/static/** - Static resources for our web app: images, icons, css, etc.

**/omf/studies/** - Each study module defines user inputs and expected outputs for simulating a certain kind of  behavior. So, for example, there's gridlabd.py that contains functions for specifying things needed from the user, setting up gridlab runs for the solver library, getting that into a glm with the right objects, and turning the output from the resulting bunch of .csv files on disk into clean data for the reporting modules.

**/omf/templates/** - HTML templates that are rendered by the web server to provide the web interface.

**/omf/uploads/** - User uploads stored here until they get put into the database.

**/omf/analysis.py** - A little bit of glue code to orchestrate the study, report and solver modules.

**/omf/feeder.py** - Code for creating in-memory representations of feeders. Heavily influenced by Gridlab GLM format. Can manipulate feeder objects, graph them, etc.

**/omf/milToGridlab.py** - Converts a pair of Milsoft Windmil .seq and .std files into a feeder object.

**/omf/omf.py** - The web server code. Each function maps a url (e.g. omf.coop/listAnalayses) to python code that generates the result.

**/omf/storage.py** - An abstraction layer for storing results. Can persist data disk or to a database depending on which class you use.

**/omf/user.py** - Functions for creating/deleting/authenticating users on omf.coop.

**/omf/work.py** - Code for sending jobs to the queue so they can be picked up by servers in our production cluster at omf.coop. Also has a mode for running all jobs locally for testing during development.
## Getting Started

Prerequisites include Python 2.7, and all the python library versions listed in [requirements.txt](https://github.com/dpinney/omf/blob/master/requirements.txt).

### Windows Installation Instructions
1. Install the 32-bit version of [Python](https://www.python.org/downloads/).

2. Install [pip python package manager](http://www.pip-installer.org/en/latest/).
    
    Download [get-pip.py](https://bootstrap.pypa.io/get-pip.py) file, put it into a folder you prefer, run "python get-pip.py" in a terminal to install it.

    ```bash
    C:\Users\CRN\Downloads>python get-pip.py
    Downloading/unpacking pip
    Downloading/unpacking setuptools
    Installing collected packages: pip, setuptools
    Successfully installed pip setuptools
    Cleaning up...
    ```

3. Install matplotlib and numpy

    Since both of the packages need compiler in Windows, couples of problems will happen if using `pip` to install them. It is suggested to install [matplotlib](http://matplotlib.org/downloads.html) and [numpy](http://sourceforge.net/projects/numpy/files/) separately from Windows executable installation files. Pick the version compatible to your Python version, and install them as usual.

4. Install Gridlab-D and NREL SAM

    Pick a suitable version of [Gridlab-D version 3.0](http://sourceforge.net/projects/gridlab-d/files/gridlab-d/Last%20stable%20release/) and [NREL SAM](https://sam.nrel.gov/content/downloads). 

5. Install Visual C++ Redistributable packages, 
    The [Visual C++ Redistributable packages](http://www.microsoft.com/en-us/download/details.aspx?id=30679#) is for C++ based Gridlab-D and NREL SAM. If you are running a 32-bit Python and Gridlab-D, choose **vcredist_x86.exe** to install.

6. If you want a stable version of the code:
    
    Get the [omf-0.1.zip](https://github.com/dpinney/omf/raw/master/dist/omf-0.1.zip) file, unzip it, locate into omf-0.1 directory.
    ```
    C:\Users\CRN\Downloads\omf-0.1\omf-0.1>python setup.py develop
    ...
    Using c:\python27\lib\site-packages
    Finished processing dependencies for omf==0.1
    ```
    It is required to install it in a **develop mode**.
    Test of installation:
    ```bash
    C:\Users\CRN\Downloads>python
    Python 2.7.6 (default, Nov 10 2013, 19:24:18) [MSC v.1500 32 bit (Intel)] on win
    32
    Type "help", "copyright", "credits" or "license" for more information.
    >>> import omf
    >>>
    ```

7. If you want the latest development version of the code, git clone this repository.

8. Run OMF
    ```bash
    C:\Users\CRN\Downloads\omf-0.1\omf-0.1\omf>python web.py
     * Running on http://127.0.0.1:5000/
     * Restarting with reloader
    ```
    OK, congratulations, you have omf deployed in your machine. Goto a Chrome web browser enter the url: http://127.0.0.1:5000/, you will get the login page.

### Windows Library Requirements (in order)
numpy>=1.8.0
MarkupSafe>=0.18
Jinja2>=2.7.2
backports.ssl-match-hostname>=3.4.0.2
decorator>=3.4.0
networkx>=1.8.1
nose>=1.3.0
pyparsing>=2.0.1
six>=1.5.2
python-dateutil>=2.2 
certifi>=14.5.14
tornado>=3.2
From Windows binaries: http://www.lfd.uci.edu/~gohlke/pythonlibs/#misc

argparse>=1.2.1
boto>=2.24.0
passlib>=1.6.2
wsgiref>=0.1.2
xlwt>=0.7.5
Werkzeug>=0.9.4 
Flask>=0.9
matplotlib>=1.3.1
Flask-Login>=0.2.9
From: https://pypi.python.org/pypi/

### Linux (64-bit only) Installation Instructions

1. Check the version of python
    ```bash
    crn@debian:~$ python 
    Python 2.7.3 (default, Mar 13 2014, 11:03:55) 
    [GCC 4.7.2] on linux2
    Type "help", "copyright", "credits" or "license" for more information.
    >>> import struct
    >>> print struct.calcsize("P") * 8
    64
    ```

2. Install pip
    ```bash
    crn@debian:~$ sudo python get-pip.py 
    [sudo] password for crn: 
    Downloading/unpacking pip
      Downloading pip-1.5.6-py2.py3-none-any.whl (1.0MB): 1.0MB downloaded
    Downloading/unpacking setuptools
      Downloading setuptools-4.0.1-py2.py3-none-any.whl (549kB): 549kB downloaded
    Installing collected packages: pip, setuptools
    Successfully installed pip setuptools
    Cleaning up...
    ```

3. Download ZIP file and unzip it
    ```bash
    crn@debian:~$ wget https://github.com/dpinney/omf/raw/master/dist/omf-0.1.zip
    crn@debian:~$ unzip omf-0.1.zip 
    ```

4. Install from `setup.py`. 
    ```bash
    crn@debian:~$ sudo python setup.py develop # suggested to install in develop mode
    ...
    Using /usr/lib/python2.7
    Finished processing dependencies for omf==0.1
    ```
    If there is any errors, please refer to [FAQ](https://github.com/dpinney/omf/wiki/FAQ).

5. Test OMF.
    ```bash
    crn@debian:~/omf-0.1$ python
    Python 2.7.3 (default, Mar 13 2014, 11:03:55) 
    [GCC 4.7.2] on linux2
    Type "help", "copyright", "credits" or "license" for more information.
    >>> import omf
    >>> from omf import models
    ```
    If there is no error, which means you have installed omf successfully, check for previous steps.

6. Install Gridlab-D.
    Gridlabd-D now has a .rpm package for linux installation. For Debian/Ubuntu based system, you need to convert it into .deb package using `alien`
    ```
    $ sudo apt-get install alien
    $ sudo alien gridlabd-3.0.0-1.x86_64.rpm
    gridlabd_3.0.0-2_amd64.deb generated
    ```
    And then install the .deb package.
    
7. Run OMF.
    ```bash
    $ cd omg-0.1/omf
    $ python web.py
    ```

### Uninstall OMF
    
Both Windows and Linux OMF can be uninstalled by the following command.
```bash
$ python setup.py uninstall
```
It will remove the link(since it installed in a develop mode) in the site-packages(Windows) or dist-packages(Linux) folder. However, you can still running OMF in the source folder by `python web.py`. The only difference is you cannot import omf in other python scripts.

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

**/omf/feeder.py** - Code for creating in-memory representations of feeders. Heavily influenced by Gridlab GLM format. Can manipulate feeder objects, graph them, etc.

**/omf/milToGridlab.py** - Converts a pair of Milsoft Windmil .seq and .std files into a feeder object.

**/omf/web.py** - The web server code. Each function maps a url (e.g. omf.coop/listAnalayses) to python code that generates the result.

**/omf/work.py** - Code for sending jobs to the queue so they can be picked up by servers in our production cluster at omf.coop. Also has a mode for running all jobs locally for testing during development.

#### Linux install debugging info:

NOTE: the following problems happened in a Debian Linux system. The commands may differ from different distribution os Linux systems.

1. **freetype** error when install matplotlib
    ```bash
    ============================================================================
                            * The following required packages can not be built:
                            * freetype
    ```
    It is a dependency of matplotlib, and pip won't install a system-level dependencies. You need to install:
    ```bash
    crn@debian:~/omf-0.1$ sudo apt-get install libfreetype6-dev 
    ```

2. GCC compile:
    ```bash
    gcc: error trying to exec 'cc1plus': execvp: No such file or directory
    error: Setup script exited with error: command 'gcc' failed with exit status 1
    Error in atexit._run_exitfuncs:
    ```
    It is because system using `gcc` to compile matplotlib, instead of using `g++`. To fix it:
    ```bash
    crn@debian:~/omf-0.1$ sudo apt-get install g++
    ```


3. **Python.h** missing:
    ```bash
    ./CXX/WrapPython.h:58:20: fatal error: Python.h: No such file or directory
    compilation terminated.
    error: Setup script exited with error: command 'gcc' failed with exit status 1
    Error in atexit._run_exitfuncs:
    ```
    Python.h is nothing but a header file. It is used by gcc to build applications. You need to install a package called python-dev. This package includes header files, a static library and development tools for building Python modules, extending the Python interpreter or embedding Python in applications. To fix it:
    ```bash
    crn@debian:~/omf-0.1$ sudo apt-get install python-dev
    ```

4. Missing png libs:
    ```bash
    /usr/include/features.h:165:0: note: this is the location of the previous definition
    src/_png.cpp:10:20: fatal error: png.h: No such file or directory
    compilation terminated.
    error: Setup script exited with error: command 'gcc' failed with exit status 1
    Error in atexit._run_exitfuncs:
    ```

5. Nonetype error:
    ```bash
    File "/usr/lib/python2.7/distutils/command/config.py", line 248, in try_link
        self._check_compiler()
      File "/tmp/easy_install-w3AiAT/numpy-1.8.1/numpy/distutils/command/config.py", line 46, in _check_compiler
      File "/usr/lib/python2.7/distutils/command/config.py", line 103, in _check_compiler
        customize_compiler(self.compiler)
      File "/tmp/easy_install-CbBzw1/matplotlib-1.3.1/setupext.py", line 194, in my_customize_compiler
    TypeError: 'NoneType' object is not callable
    Error in atexit._run_exitfuncs:
    Traceback (most recent call last):
      File "/usr/lib/python2.7/atexit.py", line 24, in _run_exitfuncs
        func(*targs, **kargs)
      File "/usr/lib/python2.7/multiprocessing/util.py", line 284, in _exit_function
        info('process shutting down')
    TypeError: 'NoneType' object is not callable
    Error in sys.exitfunc:
    ```
    It is because the when checking the system error, you need to change system encoding from __ascii__ to __utf-8__. To fix it in python command:
    ```bash
    crn@debian:~/omf-0.1$ python 
    Python 2.7.3 (default, Mar 13 2014, 11:03:55) 
    [GCC 4.7.2] on linux2
    Type "help", "copyright", "credits" or "license" for more information.
    >>> import sys
    >>> sys.getdefaultencoding()
    'ascii'
    >>> reload(sys)
    <module 'sys' (built-in)>
    >>> sys.setdefaultencoding("UTF-8")
    >>> sys.getdefaultencoding()
    'UTF-8'
    ```

6. `numpy` and `matplotlib` error:
    ```bash
    Cannot compile 'Python.h'. Perhaps you need to install python-dev|python-devel.
    ```
    It is highly recommended to install numpy and matplotlib separately. Since the compile processing in omf installation is a bit intricate. 
    ```bash
    $ sudo pip install numpy, matplotlib
    ```         
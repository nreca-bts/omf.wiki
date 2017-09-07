### Windows Installation Instructions

Tested and confirmed to work on Windows 2k12 on 25 January 2017.

0. Install the 32-bit version of [Python 2.7.13](https://www.python.org/downloads/).

1. Some requirements need to be installed before running the OMF installation script. For the Python libraries, make sure you choose the 32-bit version built for Python 2.7. Requirements:
	* [git](https://www.git-scm.com/download/win)
	* [Gridlab-D version 3.0](http://sourceforge.net/projects/gridlab-d/files/gridlab-d/Last%20stable%20release/)
	* [Visual C++ Redistributable packages](http://www.microsoft.com/en-us/download/details.aspx?id=30679#), specifically the **vcredist_x86.exe** version.
	* [ffmpeg](https://ffmpeg.org/download.html)
	* [Microsoft Visual C++ Compiler for Python 2.7](https://www.microsoft.com/en-us/download/details.aspx?id=44266)
	* Install matplotlib, try to get matplotlib-2.0.2-cp27-cp27m-win32.whl (works for sure, get python wheel not source)
	```
	pip install matplotlib

	```
	* go to line 60 in setup.py and change (make sure to use double \ or single /)
	```
	install_requires = open('C:\\Users\\...\\omf\\requirements.txt').readlines(), 

	```
	* ******Installs you may require:******
	* pip install Graphviz (Note: if pip does not work make sure to add to path)
	* [Pygraphviz](http://www.lfd.uci.edu/~gohlke/pythonlibs/#pygraphviz), make sure you get pygraphviz‑1.3.1‑cp27‑none‑win32.whl
	* [Freetype](https://pypi.python.org/pypi/freetype-py/)

2. Get the OMF source with git:
	```
	git clone https://github.com/dpinney/omf.git
	```

3. Run the installation script in the omf directory

	```
	c:\Python27\python.exe setup.py develop
	#if this^ does not work try:
	'omfpath' setup.py develop
	```

4. Test by starting the web server with ```c:\Python27\python.exe web.py``` in the omf/omf/directory. You should then be able to access the login page at http://127.0.0.1:5000/. The default user/pass is admin/admin.

### Unix (apt-based) Installation Instructions

Tested and confirmed to work on Ubuntu 14.04 on 6 May 2015.

0. Make sure you have Python 2.7.1 or later.

1. Install the pre-requisite packages:
	```bash
	sudo apt-get install python-pip git unixodbc-dev libfreetype6-dev \
	pkg-config python-dev python-numpy alien python-pygraphviz \
	python-pydot ffmpeg mdbtools python-cairocffi
	```

	You'll also need to install [GridLAB-D](http://sourceforge.net/projects/gridlab-d/files/gridlab-d/Last%20stable%20release/) from an RPM. On apt-based systems after downloading the 3.1 release:
	
	```bash
	sudo alien gridlabd-3.2.0-1.x86_64.rpm
	sudo dpkg -i gridlabd-3.2.0-1.x86_64.deb
	sudo apt-get install -f
	```

2. Get the OMF source with git:
	```
	git clone https://github.com/dpinney/omf.git
	```

3. Run the installation script in the omf directory

	```
	sudo python setup.py develop
	```

4. Test by starting the web server with `python web.py` in the omf directory. You should then be able to access the login page at http://127.0.0.1:5000/. The default user/pass is admin/admin.

### Red Hat/CentOS Installation Instructions

```
$ mkdir NRECA
$ cd NRECA
$ yum install git
$ git clone https://github.com/dpinney/omf.git
$ cd omf
$ pip install -r requirements.txt
$ sudo yum install graphviz
$ sudo yum install gcc
$ pip install pygraphviz
$ python setup.py develop
```
Download Gridlab-D rpm from Gridlab website
```
$ yum install xerces-c
```
Install Gridlab-D rpm
```
$ rpm -Uvh gridlabRpmName.rpm
$ sudo rpm --import http://li.nux.ro/download/nux/RPM-GPG-KEY-nux.ro
$ sudo rpm -Uvh http://li.nux.ro/download/nux/dextop/el7/x86_64/nux-dextop-release-0-5.el7.nux.noarch.rpm
$ sudo yum install ffmpeg ffmpeg-devel -y
```


### Mac OS X Installation Instructions

Tested and confirmed on 5 August 2017 (on macOS Sierra 10.12.6).

Download and install the [brew package manager](http://brew.sh) and then in Terminal.app execute the following commands:

You'll need to install [pygraphviz](http://www.alexandrejoseph.com/blog/2016-02-10-install-pygraphviz-mac-osx.html) separately, before running setup.py.

```
$ brew install python unixodbc ffmpeg mdbtools

$ brew link --overwrite python

$ git clone https://github.com/dpinney/omf.git

$ cd omf

$ pip install -r requirements.txt

$ python setup.py develop

$ cd omf

$ python web.py
```

You'll also need to install [GridLAB-D](http://sourceforge.net/projects/gridlab-d/files/gridlab-d/Last%20stable%20release/), following these [installation instructions for OS X](https://github.com/dpinney/omf/wiki/Dev-~-Mac-OS-X-GLD-Install-Instructions).

### Contributing Back

To contribute your changes back to the OMF, follow the above steps on a forked copy of the repo and send us a pull request. Full details on the process are at https://help.github.com/articles/fork-a-repo/.

### Uninstall
	
Both Windows and Linux OMF can be uninstalled by running the following command in the OMF directory.

```
python setup.py uninstall
```

The link in the site-packages (Windows) or dist-packages (Linux) folder will be removed. The code will remain where you cloned it until you delete it.
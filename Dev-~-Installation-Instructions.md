### Windows Installation Instructions

0. Install the 32-bit version of [Python 2.7.13](https://www.python.org/downloads/). Make sure you add Python to your PATH system variable.

1. Some requirements need to be installed before running the OMF installation script.
	* [git](https://www.git-scm.com/download/win)
	* [Chocolatey](https://chocolatey.org/install)

2. Get the OMF source with git:
	```
	git clone https://github.com/dpinney/omf.git
	```

3. Run the installation script in the omf directory

	```
	python install.py
	```
4. In some cases, the Windows command prompt does not refresh the newly install environment variables(namely git). If you see the error:```'pip' is not recognized as an internal or external command, operable program or batch file.```. The following commands will refresh the environment variables and re-run the installation script.

	```
	refreshenv
	python install.py
	```
	
4. Test by starting the web server with ```python web.py``` in the omf/omf/directory. You should then be able to access the login page at http://127.0.0.1:5000/. The default user/pass is admin/admin.

### Unix (apt-based) Installation Instructions

0. Make sure you have Python 2.7.1 or later.

1. Install the pre-requisite packages:
	```
	sudo apt-get install git
	```

2. Get the OMF source with git:
	```
	git clone https://github.com/dpinney/omf.git
	```

3. Run the installation script in the omf directory

	```
	python install.py 
	```

4. Test by starting the web server with `python web.py` in the omf directory. You should then be able to access the login page at http://127.0.0.1:5000/. The default user/pass is admin/admin.

### Red Hat/CentOS Installation Instructions

0. Make sure you have Python 2.7.1 or later.

1. Install the pre-requisite packages:
	```
	sudo yum install git
	```

2. Get the OMF source with git:
	```
	git clone https://github.com/dpinney/omf.git
	```

3. Run the installation script in the omf directory

	```
	python install.py 
	```
4. Test by starting the web server with `python web.py` in the omf directory. You should then be able to access the login page at http://127.0.0.1:5000/. The default user/pass is admin/admin.

### Mac OS X Installation Instructions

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
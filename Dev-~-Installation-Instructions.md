### Windows Installation Instructions

0. Install the 32-bit version of [Python 2.7.13](https://www.python.org/downloads/). Make sure you select the one optional installation component that adds Python to the path.

1. Some requirements need to be installed before running the OMF installation script.
	* [git](https://www.git-scm.com/download/win)
	* [Chocolatey](https://chocolatey.org/install)
	* [VCPython27](https://www.microsoft.com/en-us/download/details.aspx?id=44266)

2. Get the OMF source with git:
	```
	git clone https://github.com/dpinney/omf.git
	```

3. With your cmd or powershell application run as administrator, run the installation script:

	```
	python install.py
	```

4. Test by starting the web server with ```cd omf; python web.py```. You should then be able to access the login page at http://127.0.0.1:5000/. The default user/pass is admin/admin.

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
*These installation instructions are not thoroughly tested, please reach out to us if you run into any issues and we will walk you through the installation and improve our install script.
1. Some requirements need to be installed before running the OMF installation script.
	* [git](https://git-scm.com/download/mac)

2. Get the OMF source with git:
	```
	git clone https://github.com/dpinney/omf.git
	```
3. Run the installation script in the omf directory

	```
	sudo python install.py 
	```

4. Test by starting the web server with `python web.py` in the omf directory. You should then be able to access the login page at http://127.0.0.1:5000/. The default user/pass is admin/admin.

### Contributing Back

To contribute your changes back to the OMF, follow the above steps on a forked copy of the repo and send us a pull request. Full details on the process are at https://help.github.com/articles/fork-a-repo/.

### Uninstall
	
Both Windows and Linux OMF can be uninstalled by running the following command in the OMF directory.

```
python setup.py uninstall
```

The link in the site-packages (Windows) or dist-packages (Linux) folder will be removed. The code will remain where you cloned it until you delete it.
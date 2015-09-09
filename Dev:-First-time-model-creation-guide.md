### Developer's first-time model creation guide

This document will serve as a guide for a first-time OMF developer creating a new functional model. It requests the developer to utilize the model skeleton files available by first renaming them and correcting the file paths and modelType parameters to the new model, adding the new desired inputs and model logic, and finally creating a default test case.

It assumes that the developer has successfully installed and setup the OMF per the wiki instructions [here](https://github.com/dpinney/omf/wiki/Dev:-Installation-Instructions). 

### Using the modelSkeleton: Rename files and fix the paths/modelType parameters
Every OMF model is described in a pair of files: a .py file that does the calculation, and an .html file that defines the user interface.

0. Make a copy of the model skeleton python and template files: modelSkeleton.py and modelSkeleton.html, renaming them to the name of your new model.

1. The skeleton model has the minimum code required for a new OMF model. Don't delete any of it.
	* For the purposes of this guide, we'll create a model named integerSum which leads the files to be renamed to integerSum.py and integerSum.html.

2. Open the python file (integerSum.py) and modify the html template filename at line 16 to the name of your template. The previous path should contain modelSkeleton.html and be changed to integerSum.html.
	```
	with open(pJoin(__metaModel__._myDir,"modelSkeleton.html"),"r") as tempFile:
	template = Template(tempFile.read())
	```

	Becomes:

	```
	with open(pJoin(__metaModel__._myDir,"integerSum.html"),"r") as tempFile:
	template = Template(tempFile.read())
	```
3. Open the template file integerSum.html, and change the title text on line 23 and modelType text on lines 30-31 to match the new model. 
	```
	<p id="titleText">A barebones skeleton of a new model</p>
	```

	Becomes:

	```
	<p id="titleText">New Integer Sum Model</p>
	```

	And

	```
<div class="shortInput">
	<label>Model Type <a href="https://github.com/dpinney/omf/wiki/Models:-modelSkeleton" target="blank">Help?</a></label>
	<input type="text" id="modelType" name="modelType" value="modelSkeleton" readonly/>
</div>
	```
	Becomes:

	```
<div class="shortInput">
	<label>Model Type <a href="https://github.com/dpinney/omf/wiki/Models:-integerSum" target="blank">Help?</a></label>
	<input type="text" id="modelType" name="modelType" value="integerSum" readonly/>
</div>
	```
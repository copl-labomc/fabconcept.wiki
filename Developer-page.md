Hello new intern, this is past intern. This page contains all the links/info about the fiber tower

### Github workflow

We work with a Github repository to manage the files for the tower. If you know how to use git and Github, you can read this section quickly. First, install git on your local computer (mandatory). I recommend using the Github desktop app as well as the Gitlens VScode extension (I prefer using VScode for git stuff but it also works with just the command line). Finally, clone the repository on your computer, using the Github desktop app.  

To add a new feature to the code, create a branch on Github from the latest develop branch (it is a good practice to first verify that it is up to date with the master branch). Each time a piece of the feature is completed, you can commit it to save it to the repository. Don't forget to add a message that very quickly summariazes the change (or just somtehing funny). To send it to the Github server, you need to push the commits. When the feature is finished, open a pull request to the develop branch (instead of the master branch which is selected as default). Simply choose the merge option to merge the new code into the develop branch. The develop branch is an intermediate step to test everything before you merge into master. Compile the code as indicated below to test the entirety of the code directly on fiber tower before going further. 

For compilation, use the auto_py_to_exe module to replace the old executable. This module is installed by running these two commands  

`pip install auto-py-to-exe`

`pip install -U pyinstaller`

Just run the py -m auto_py_to_exe command, select the python file, select "One file", select "Window based" and in the settings, change the output directory to the Executables folder. Test the executable before pushing (sometimes it work with the code but not the executable). When the develop branch is working perfectly, make a pull request to the master branch. This one needs to be reviewed and approved by Claudine or another intern. When everything is reviewed and approved, use the regular merge option to merge into master (squash and merge messes with the commit timeline).


A Github bot was added on Slack to notify everyone when changes are made to the Github repository. This includes commits, pull requests and issues. 


### [[Fiber Tower Design|Fiber Tower Design]]
This page contains all the information for the current fiber tower's physical design.

### Repository structure

![fabconcept file tree](https://github.com/user-attachments/assets/9640c705-bbe4-483a-ae1b-74f1d893ccd4)


### [[Code documentation|Automatic Code documentation]]

The python code documentation is created automatically. These are the steps to do the same  
Install [[pdoc|https://pdoc.dev/docs/pdoc.html]]  
Clone the wiki repo  
Run the command  


`py -m pdoc CODE.py > PATH TO WIKI REPO\doc_file_name.md`  
Example:

`py -m pdoc GUI.py > ..\..\..\..\Documentation\fabconcept.wiki\doc.md`                                                                                                             

(Has to be relative file path for some reason)

I do recommend however to look directly at the code to understand it. I made sure to include as much comments as possible to explain everything.

### [[Tower control circuit schematics|Tower control circuit schematics]]
See the circuits page

### Identification
To identify samples, data files, etc. use the labOMC standard:  
Initials YearMonthDay-Number
Ex: AA123456-00

### New ideas/features
All of the new ideas or features requested by you the developper or the team need to be added to the Github Issues page. When you work on a certain issue, assign yourself to the issue to let everyone know what you are working on.

That being said, I believe the first thing to do should be finishing up the electronics. A box from digikey should have already arrived (It took too long for me to receive). Early designs of the electronics box can be found in my lab notebooks on Airtable (the last ones). I soldered everything instead of using a breadboard so everything stays in place. It's not perfect and can still be upgraded.


_**Note concerning Solidworks used at COPL for Computer-Aided Design**_ : Make sure you have all the parts of the assembly in the file when you open it. Solidworks can create an assembly by opening the parts in the same folder, so if you try to open an assembly and the file cannot find the parts, an error will occur.
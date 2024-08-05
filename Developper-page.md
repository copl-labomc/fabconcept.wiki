Hello new intern, this is past intern. This page contains all the links/info about the fiber tower


### [[Fiber Tower Design|Fiber Tower Design]]
This page contains all the information for the current fiber tower's physical design.

### Repository structure

(Find a way to print a nice tree command here)  
![fabconcept file tree](https://github.com/copl-labomc/fabconcept/assets/151687285/e7c7df5c-e074-4b27-82e9-794a25ab4b47)

### [[Code documentation|Automatic Code documentation]]

The python code documentation is created automatically. These are the steps to do the same  
Install [[pdoc|https://pdoc.dev/docs/pdoc.html]]  
Clone the wiki repo  
Run the command  

`py -m pdoc CODE.py > PATH TO WIKI REPO\doc_file_name.md`  
Example:

`py -m pdoc GUI.py > ..\..\..\..\Documentation\fabconcept.wiki\doc.md`                                                                                                             

(Has to be relative file path for some reason)

### [[Tower control circuit schematics|Tower control circuit schematics]]


### Identification
To identify samples, data files, etc. use the labOMC standard:  
Initials YearMonthDay-Number
Ex: AA123456-00

### New ideas/features
All of the new ideas or features requested by you the developper or the team need to be added to the Github Issues page. When you work on a certain issue, assign yourself to the issue to let everyone know what you are working on.

### Github bot
A Github bot was added on Slack to notify everyone when changes are made to the Github repository. This includes commits, pull requests and issues. 

_**Note concerning Solidworks used at COPL for Computer-Aided Design**_ : Make sure you have all the parts of the assembly in the file when you open it. Solidworks can create an assembly by opening the parts in the same folder, so if you try to open an assembly and the file cannot find the parts, an error will occur.
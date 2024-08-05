# Welcome to the fabconcept wiki!

This is the official documentation wiki for the development of the plastic fiber drawing tower.

### If you are the new developper, see the developper page [[here|Developper page]]

### If you are simply using the fiber tower, see the user guide [[here|User Guide]]



### [[Fiber Tower Design|Fiber Tower Design]]
This page contains all the information for the current fiber tower's physical design.

### Repository structure

(Find a way to print a nice tree command here)  
![fabconcept file tree](https://github.com/copl-labomc/fabconcept/assets/151687285/e7c7df5c-e074-4b27-82e9-794a25ab4b47)

### Code documentation

Install [[pdoc|https://pdoc.dev/docs/pdoc.html]]  
Clone the wiki repo  
Run the command  

`py -m pdoc CODE.py > PATH TO WIKI REPO\doc_file_name.md`  
Example:

`py -m pdoc GUI.py > ..\..\..\..\Documentation\fabconcept.wiki\doc.md`                                                                                                             

(Has to be relative file path for some reason)

### [[Tower control circuit schematics|Tower control circuit schematics]]

(Future electronics page)

### [[User Guide|User Guide]]

### Identification
Initials YearMonthDay-Number
Ex: AA 123456-00


_**Note concerning Solidworks used at COPL for Computer-Aided Design**_ : Make sure you have all the parts of the assembly in the file when you open it. Solidworks can create an assembly by opening the parts in the same folder, so if you try to open an assembly and the file cannot find the parts, an error will occur.
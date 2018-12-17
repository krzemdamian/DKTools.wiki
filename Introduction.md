### Current version
The current version of DKTools is eventually named as DKTools_v2.0.  
It was refactored to the object-oriented manner. Python scripts are no longer hardcoded to the C# code. Now all python scripts are registered in the XML file with scripts buttons configuration. How to add your own python scripts as buttons in DKTools app you can find on DKTools wiki.
DKTools on ribbon now looks like that:  
![](image/Introduction/new_ribbon.png)  
The idea was to use blue icons to express that these are C# buttons.  All buttons which are registered in xml configuration file are placed in one of the pulldown button, like so:  
![](image/Introduction/new_ribbon-pull_down.png)  
All other buttons are registered via XML file.  
Icons are downloaded from [flaticon.com](https://flaticon.com).

### Previous version
DKTools was initially created as an experiment in IronPython.  
Little C# knowledge allowed to create the assembly which was interpreting python scripts.  
C# engines were passing Revit API objects which were needed for command logic execution.  
Objects were exchanged between C# code and IronPython through DLR scopes which are scripts execution environment.  
The first ribbon was looking like this:  
(_**click image** to open in full resolution_)
[![old_ribbon](image/Introduction/old_ribbon.png)](https://raw.githubusercontent.com/wiki/krzemdamian/DKTools/image/Introduction/old_ribbon.png)

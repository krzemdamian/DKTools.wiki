## Parameter Editior
### Description
Parameter editor is a dockable panel for Revit.  
It helps to edit length notated in 4 or 5 digit string chunk where one unit is 1/32".

### Icon
![Parameter Editor icon](image/Ribbon/parameter_editor_ribbon.png)

### Animation
_**click gif** to open in full resolution_

[![gif showing Parameter Editor usage](image/ParameterEditor/parameter_editor-8.gif)](https://raw.githubusercontent.com/wiki/krzemdamian/DKTools/image/ParameterEditor/parameter_editor-8.gif)

### How it works
* Element selection handling is performed by SelectionWatcher (_see post on The Building Coder blog [link](https://thebuildingcoder.typepad.com/blog/2010/09/selection-watcher-using-idling-event.html)_)
* Dockable Panel is a WPF page registered on Revit startup
* Highlight is created in RichTextBox
* Whole feature is run by SelectionWatcher event and richtextbox events
* There is a separtion of concerns in MVVM manner
* Code behind has not been eliminated as desired in MVVM pattern
* MVP version without other button command yet implemented
* Revit transactions are used for element parameter update
* Multiple selection is handled by parameter validations

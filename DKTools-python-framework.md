## Framework strucutre


## Available objects
### "rvt" module:
\_**app_** - is an [UIControlledApplication](http://www.revitapidocs.com/2018/4638c568-a118-1d57-ceed-a57595202644.htm) object   

\_**event_path_**  is a .NET framework List object. You use this variable to point DKTools what script should be invoked in the [ExternalEvent ](http://www.revitapidocs.com/2018/05089477-4612-35b2-81a2-89c4f44370ea.htm). External script path have to be saved on the first list element: rvt.\_event_path_[0] = 'Test/my_script_invoked_from_external_event.py'. In this case DKTools app will invoke script saved at: *X*:\ProgramData\Autodesk\Revit\Addins\\*XXXX*\DKTools\PythonScripts\Test\my_script_invoked_from_external_event.py     

\_**event_** is [ExternalEvent ](http://www.revitapidocs.com/2018/05089477-4612-35b2-81a2-89c4f44370ea.htm). You use this object to invoke script saved to rvt.\_event_path_[0] variable in external event.  

\_**variables_** this is a Dictionary\<string, dynamic\>. Thanks to this dictionary you can save all your object you want to share between other scripts. This is repository you preserve information between command invocations.  
# Framework structure
DKTools have the ability to create buttons and invoke scripts you have registered in ..\DKTools\PythonScripts\\**ScriptsSettings.xml**.  
On more how to register your script visit [How to add your own script?](https://github.com/krzemdamian/DKTools/wiki/How-to-add-your-own-script%3F) wiki page.  
Behind the scenes, the DKTools app emits types based on the XML configuration to the dynamic assembly and saves it at ..\DKTools\PythonScripts\\**DynamicProxy.dll**.  
The procedure takes place at Revit application startup. Revit API requires those types to invoke Revit commands.  
  
When a command is invoked in Revit Ribbon, Revit API invoke Execute method in DynamicProxy.dll type created for your registered script. In the next step, the type in the DynamicProxy.dll invokes RunScript method in MyPythonEngine. The method executes python script. MyPythonEngine is a type responsible for running and managing python scripts.
When the script is used for the first time MyPythonEngine compiles the script and saves in its memory. Thanks to that mechanism concurrent command invocations are immediate.

# Framework objects
## Script variables  

\_**command_data_** - [ExternalCommandData](http://www.revitapidocs.com/2018/8f9f1ed0-9647-2690-c790-a0c95590964a.htm) is  a class that contains a reference to Application and View which are needed by an external command. This is an entry point to Revit API in an external command. Thanks to this object you can retrieve information about current element selection, elements, elements' properties, views, etc. You can perform modifications to the Revit document using transactions. This is by far the most importatnt object in the script.   
  
\_**my_path_** - string with the path where the script is saved. DKTools passes this value to your script.
\_app_path_** - string with the path to the folder where DKTools app is saved. DKTools passes this value to your script.  
  
\_**debug_** - bool value. You set this value.  When set to true it prevents MyPythonEngine from compiling it to memory. The python script is interpreted each time Revit command associated with the script is invoked. Any changes implemented to the script are reflected in the command behavior. You don't have to reboot the Revit program. Should be set to "True" when the script is being developed.  
  
\_**error_message_** - string you set with the message displayed when command failed. Read more on IExternalCommand interface at [revitapidocs.com](http://www.revitapidocs.com/2018/ab42c8d3-d361-88d2-5043-2d427d1238fc.htm)  
  
\_**element_set_** - *Element set indicating problem elements to display in the failure dialog. This will be used only if the command status was "Failed".* Read more on IExternalCommand interface at [revitapidocs.com](http://www.revitapidocs.com/2018/ab42c8d3-d361-88d2-5043-2d427d1238fc.htm)  
  
  

## Module "rvt" 
\_**app_** - is an [UIControlledApplication](http://www.revitapidocs.com/2018/4638c568-a118-1d57-ceed-a57595202644.htm) object   

\_**event_path_**  is a .NET framework List object. You use this variable to point DKTools what script should be invoked in the [ExternalEvent ](http://www.revitapidocs.com/2018/05089477-4612-35b2-81a2-89c4f44370ea.htm). External script path have to be saved on the first list element: rvt.\_event_path_[0] = 'Test/my_script_invoked_from_external_event.py'. In this case DKTools app will invoke script saved at: *X*:\ProgramData\Autodesk\Revit\Addins\\*XXXX*\DKTools\PythonScripts\Test\my_script_invoked_from_external_event.py     

\_**event_** is [ExternalEvent ](http://www.revitapidocs.com/2018/05089477-4612-35b2-81a2-89c4f44370ea.htm). You use this object to invoke script saved to rvt.\_event_path_[0] variable in external event.  

\_**variables_** this is a Dictionary\<string, dynamic\>. Thanks to this dictionary you can save all your object you want to share between other scripts. This is repository you preserve information between command invocations.  


## Own script development
*in progress*  
*here you will find tips how to develop your own script*
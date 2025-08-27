2024-10-03 02:50
Status: #child
Tags: [[python]] [[pythonlibraries]] [[blender]] [[tutorial]]
## Installing Blender python API

==Blender must be installed in device==

Finder it's Contents Folder 
MacOS:
```
/Applications/Blender.app/Contents/Resources/3.6/python/bin
```

Use it's python interpreter and shit and pip to install shit you want
```
/Applications/Blender.app/Contents/Resources/3.6/python/bin/python3.10 -m pip install bpy
```
 
-  -m pip, it tells Python  to run the pip module as a script, enabling you to perform module installations and management directly from the command line.
 - In this case, it's using the Python interpreter located at /Applications/Blender.app/Contents/Resources/3.6/python/bin/python3.10, which is the Python version bundled with Blender and bpy only supports that env of python.
### References 




---
Linked mentions:

https://stackoverflow.com/questions/78110373/how-to-install-bpy-module-python-linux
https://developer.blender.org/docs/handbook/building_blender/python_module/
https://docs.blender.org/api/current/info_tips_and_tricks.html
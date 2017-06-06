
# custom project variables


https://stackoverflow.com/questions/4249844/visual-studio-custom-project-variables

You can follow any solution as described below.

1. Set the environment variable in a batch file. Create a batch file and insert code like the following:

set MY_INCLUDES_DIR=D:\MyIncludes
call "C:\Program Files (x86)\Microsoft Visual Studio 10.0\Common7\Tools\vsvars32.bat"
"C:\Program Files (x86)\Microsoft Visual Studio 10.0\Common7\IDE\devenv.exe"  D:\MySolution.sln
Then start the Visual Studio solution by double-clicking this file. An advantage of this approach is that all projects can use the same environment variable.

2. Define an xml tag in a Visual Studio project file within a PropertyGroup. One preexisting PropertyGroup that you can use for this purpose is the one with the label "UserMacros", which is empty by default.
```
<PropertyGroup Label="UserMacros">
    <!-- Add the following line. -->
    <MY_INCLUDES_DIR>D:\MyIncludes\</MY_INCLUDES_DIR>
</PropertyGroup>
```

3. Create a system environment variable named MY_INCLUDES_DIR.
4. Go to View(menubar) -> Property Manager. Select project, select platform and configuration, right click on Microsoft.Cpp.x64.user then go to User Macros Tab and click on Add Macros.



Whether you choose option 1, 2, 3, or 4, you can then refer to $(MY_INCLUDES_DIR) in your Visual Studio project files.
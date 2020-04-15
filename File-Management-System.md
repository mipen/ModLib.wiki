## Getting Started with the FileDatabase
To use the File Management System, your object needs to implement the [ISerialisableFile](https://github.com/mipen/ModLib/wiki/ISerialisableFile) interface. This is located in the ModLib.Interfaces namespace.

## Loading Files
To load files for your mod, you will need to call the `public static bool Initialise(string moduleName)` method in the FileDatabase static class.

This should be one of the first things you do when your mod loads. As such, it should be called inside the `OnSubModuleLoad()` method of your SubModule class. `FileDatabase.Initialise()` takes one argument - the folder name of your module. It is recommended to store your ModuleFolderName in a static variable somewhere, as it is used in other cases as well.
Example:
```
public const string ModuleFolderName = "TestMod";
protected override void OnSubModuleLoad()
{
     try
     {
          FileDatabase.Initialise(ModuleFolderName);
     }
     catch(Exception ex)
     {
     }
}
```
This will load all files located in the `Modules/TestMod/ModuleData/Loadables` directory, including sub-folders within that directory.

## Retrieving Instances from FileDatabase
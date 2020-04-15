# FileDatabase
## Methods
* [`Initialise`](#initialise)
* [`Get<T>`](#gett)
* [`SaveToFile`](#savetofile)
* [`DeleteFile`](#deletefile)
* [`GetFileNameFor`](#getfilenamefor)
* [`GetPathForModule`](#getpathformodule)

&nbsp;
## `Initialise`
```
public static bool Initialise(string moduleFolderName)
```
### Arguments
* `moduleFolderName` - The name of the folder for the mod which is calling the method.

### Returns
* `bool` - Returns `true` if the operation was successful and all files were loaded. Returns `false` if an exception occurred.

### Usage
This method is used to load all files for the given mod. It should be called on startup, for example in the `SubModule.OnSubModuleLoad` method. Pass the folder name of your module to the method and it will load all files into the FileDatabase. Object instances can then be be retrieved using the [`Get<T>`](#gett) method.

&nbsp;
## `Get<T>`
```
public static T Get<T>(string id)
```
### Arguments
* `T` - the type of the object to be retrieved from the FileDatabase.
* `id` - The ID of the object to be retrieved from the FileDatabase.

### Returns
* `T` - Returns the instance of the object of type `T` with the given ID from the FileDatabase. If there is no type `T` or the ID doesn't exist in the FileDatabase, returns `null`.

### Usage
This method is used to retrieve an instance of an object from the FileDatabase. Pass the type `T` and the `id` and the method will search the FileDatabase for an instance of type `T` with the same `id`. If it cannot find anything, it will return null. The best practice is to check if the retrieved object is null before doing something with it. 
```
SomeClass someClass = FileDatabase.Get<SomeClass>("someID");
if(someClass !=null)
{
     //Do something
}
```

&nbsp;
## `SaveToFile`
```
public static bool SaveToFile(string moduleFolderName, ISerialisableFile sf, Location location = Location.Loadables)
```
### Arguments
* `moduleFolderName` - The folder name of your module.
* `sf` - The instance of the object to be saved to file.
* `location` - Optional: The location to save the file to. It will save it to the `ModuleData/Loadables` folder by default, but can be set to save to the Configs folder if desired.

&nbsp;
## `DeleteFile`
```
public static bool DeleteFile(string moduleName, string fileName, Location location = Location.Modules)
public static bool DeleteFile(string moduleName, ISerialisableFile sf, Location location = Location.Modules)
```
### Arguments

&nbsp;
## `GetFileNameFor`
```
public static string GetFileNameFor(ISerialisableFile sf)
```
### Arguments

&nbsp;
## `GetPathForModule`
```
public static string GetPathForModule(string moduleName, Location location)
```
### Arguments

# FileDatabase
## Methods
* [`Initialise`](#initialise)
* [`Get<T>`](#gett)
* [`SaveToFile`](#savetofile)
* [`DeleteFile`](#deletefile)
* [`GetFileNameFor`](#getfilenamefor)
* [`GetPathForModule`](#getpathformodule)

## `Initialise`
```
public static bool Initialise(string moduleFolderName)
```
### Arguments
* `moduleFolderName` - The name of the folder for the mod which is calling the method.

### Returns
* `bool` - Returns `true` if the operation was successful and all files were loaded. Returns `false` if an exception occurred.

## `Get<T>`
```
public static T Get<T>(string id)
```
### Arguments

## `SaveToFile`
```
public static bool SaveToFile(string moduleFolderName, ISerialisableFile sf, Location location = Location.Modules)
```
### Arguments

## `DeleteFile`
```
public static bool DeleteFile(string moduleName, string fileName, Location location = Location.Modules)
public static bool DeleteFile(string moduleName, ISerialisableFile sf, Location location = Location.Modules)
```
### Arguments

## `GetFileNameFor`
```
public static string GetFileNameFor(ISerialisableFile sf)
```
### Arguments

## `GetPathForModule`
```
public static string GetPathForModule(string moduleName, Location location)
```
### Arguments

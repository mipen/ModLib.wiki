Your settings class will be the basis for the settings in your mod. This class will hold all of the setting data that you need and will be serialised and deserialised to keep that data between game sessions.
This page will go through the steps to set up your settings class for use with the Settings System.
### Inheritance
The first step is to inherit from the base settings type.
```
public class MySettingsClass : SettingsBase
{

}
```
This is the abstract [`SettingsBase`](https://github.com/mipen/ModLib/wiki/SettingsBase) class in the `ModLib` namespace. When you inherit from this class, there will be a few properties that you need to override.
```
public override string ModName => "MyMod";
public override string ModuleFolderName => MyModFolder;
public const string SettingsInstanceID = "MyModSettings";
```
* `ModName` is the name of your mod. This is what will be displayed in the Mod Settings Menu.
* `ModuleFolderName` is the name of your module's folder (the folder that you place in the game's `Modules` folder). This is used when the Settings System saves your settings class to file.
* `SettingsInstanceID` is the ID of your settings class. This is used to identify it in the [SettingsDatabase](https://github.com/mipen/ModLib/wiki/SettingsDatabase). This should be unique to your mod. Generally, including your mod's name in this will help to ensure that it is unique.

Once you have these set up, you are ready to start adding setting properties to your class.

## Properties
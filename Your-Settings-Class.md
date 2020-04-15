Your settings class will be the basis for the settings in your mod. This class will hold all of the setting data that you need and will be serialised and deserialised to keep that data between game sessions.
This page will go through the steps to set up your settings class for use with the Settings System.
### Inheritance
The first step is to inherit from the base settings type.
```
public class MySettingsClass : SettingsBase
```
This is the abstract [`SettingsBase`]() class in the `ModLib` namespace.
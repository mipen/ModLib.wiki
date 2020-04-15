Your settings class will be the basis for the settings in your mod. This class will hold all of the setting data that you need and will be serialised and deserialised to keep that data between game sessions.
This page will go through the steps to set up your settings class for use with the Settings System.

### Contents
* [Inheritance](#inheritance)
* [Accessing Your Settings Class](#accessing-your-settings-class)
* [Properties](#properties)
* [Registering Your Settings Class with the SettingsDatabase](#registering-your-settings-class-with-the-settingsDatabase)
* [Saving your Settings Class](#saving-your-settings-class)
* [Enabling Settings to be used with the Settings Menu](#enabling-settings-to-be-used-with-the-settings-menu)
* [Grouping Settings Together in the Settings Menu](#grouping-settings-together-in-the-settings-menu)
* [Conclusion](#conclusion)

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
[XmlElement]
public override string ID { get; set; } = "MyModSettings";
```
* `ModName` is the name of your mod. This is what will be displayed in the Mod Settings Menu.
* `ModuleFolderName` is the name of your module's folder (the folder that you place in the game's `Modules` folder). This is used when the Settings System saves your settings class to file.
* `ID` is the ID of your settings class. This is used to identify it in the [SettingsDatabase](https://github.com/mipen/ModLib/wiki/SettingsDatabase). This should be unique to your mod. Generally, including your mod's name in this will help to ensure that it is unique. Make sure this is tagged with the `[XmlElement]` attribute from the `System.Xml.Serialization` namespace. This is required to ensure the ID is saved when the settings class is serialised.

It is safest to store your settings class' ID in a constant string value, so that you can use it throughout your mod and there is no risk of you writing it incorrectly.
```
public const string InstanceID = "MyModSettings";
```
And then you can initialise the ID property using this constant.
```
public override string ID { get; set; } = InstanceID;
```
### Accessing Your Settings Class
To access your settings class from elsewhere in your mod, you can call the `SettingsDatabase.GetSettings` method from the [SettingsDatabase](https://github.com/mipen/ModLib/wiki/SettingsDatabase) class. This method takes an ID string and returns the settings class with that ID value.

The recommended method for getting your settings class instance is to include a static "Instance" property inside the class.
```
public static MySettingsClass Instance
{
     get
     {
          return (MySettingsClass)SettingsDatabase.GetSettings(InstanceID);
     }
}
```
This will automatically call the `SettingsDatabase.GetSettings` method and retrieve the instance of your settings class from the SettingsDatabase. Now you can call `MySettingsClass.Instance` to access the instance of your settings class.

### Properties
You are now ready to start adding properties to your class. The properties you use will represent the setting values for your mod.
```
[XmlElement]
public float SomeMultiplier {get; set;} = 1.5f;
[XmlElement]
public bool MultiplierEnabled {get; set;} =true;
```
The properties you use should include a getter and a setter. You should initialise the property to the default value you want the setting to start at.
To ensure the setting is serialised and deserialised properly, add the `[XmlElement]` attribute to the property. This is in the `System.Xml.Serialization` namespace.

### Registering Your Settings Class with the SettingsDatabase
Now that your settings class is setup, you can register it with the [`SettingsDatabase`](https://github.com/mipen/ModLib/wiki/SettingsDatabase)`.RegisterSettings` method.
This should be done in the `OnSubModuleLoad` method of your mod's `SubModule` class, after you have initialised the [FileDatabase](https://github.com/mipen/ModLib/wiki/FileDatabase).
```
public class MyModSubModule : MBSubModuleBase
{
     protected override void OnSubModuleLoad()
     {
          try
          {
               FileDatabase.Initialise("MyModFolder");
               MyModSettings settings = FileDatabase.Get<MyModSettings>(MyModSettings.InstanceID);
               if(settings == null) settings = new MyModSettings();
               SettingsDatabase.RegisterSettings(settings);
          }
          catch(Exception ex)
          {
               //Handle exceptions
          }
     }
}
```
Use the [FileDatabase](https://github.com/mipen/ModLib/wiki/FileDatabase) to load the instance of your settings class. Remember that the `FileDatabase.Get<T>` method returns null if it couldn't find an instance with the given type and ID. We can use this to tell if the settings file has been created or not.
<br/>The line `if(settings == null) settings = new MyModSettings();` will create a new instance of your settings class if it has not been created before.

Registering your settings class with the [SettingsDatabase](https://github.com/mipen/ModLib/wiki/SettingsDatabase) will add it to the database and allow it to be found when calling the `SettingsDatabase.GetSettings` method.

### Saving your Settings Class
Now that your settings class is set up and in use, you may want to save it to file.<br/>
You can do this using the `SettingsDatabase.SaveSettings` method. Pass the instance of your settings class to the method and it will be saved to file.
```
SettingsDatabase.SaveSettings(MyModSettings.Instance);
```
Whenever you change a value in your settings class in your mod, you should call the `SettingsDatabase.SaveSettings` method to commit that change to file. The exception to this is when the settings are changed in the Settings Menu, as it is saved automatically by the Settings Menu in this case.

### Enabling Settings to be used with the Settings Menu
Now that you have your settings class setup and ready to use, you can set it up to be configured in the Settings Menu.<br/>
By virtue of existing and being registered with the [SettingsDatabase](https://github.com/mipen/ModLib/wiki/SettingsDatabase), your mod will be listed in the Settings Menu. You will notice that there are no settings shown when you click on your mod in the menu though.<br/>
You must use the [`SettingProperty`](https://github.com/mipen/ModLib/wiki/SettingPropertyAttribute) attribute to tell the Settings Menu that the property is something that can be shown. The Settings Menu can currently only use properties which are of bool, int or float types.
```
[XmlElement]
[SettingProperty("SomeMultiplier",1f,3f,"This is a multiplier")]
public float SomeMultiplier {get; set;} = 1.5f;
[XmlElement]
[SettingProperty("SomeMultiplier Enabled","Enables SomeMultiplier")]
public bool MultiplierEnabled {get; set;} =true;
```
Now if you open the settings menu and select your mod, you will see that the settings are listed and can be changed. It is that easy to add settings to the menu!
<br/>
<br/>
For more advanced use cases, check the [`SettingProperty`](https://github.com/mipen/ModLib/wiki/SettingPropertyAttribute) attribute wiki page.

### Grouping Settings Together in the Settings Menu
To group settings together, you can add the [`SettingPropertyGroup`](https://github.com/mipen/ModLib/wiki/SettingPropertyGroupAttribute) attribute to your property.
```
[XmlElement]
[SettingProperty("Some Multiplier",1f,3f,"This is a multiplier")]
[SettingPropertyGroup("Group 1")]
public float SomeMultiplier {get; set;} = 1.5f;
[XmlElement]
[SettingProperty("Some multiplier Enabled","Enables SomeMultiplier")]
[SettingPropertyGroup("Group 1")]
public bool MultiplierEnabled {get; set;} =true;
[XmlElement]
[SettingProperty("Some Other Multiplier",1f,3f,"This is another multiplier")]
[SettingPropertyGroup("Group 2")]
public float SomeOtherMultiplier {get; set;} = 1.5f;
```
This will add the `SomeMultiplier` and `MultiplierEnabled` setting properties to `Group 1` and the `SomeOtherMultiplier` setting property to `Group 2`. They will be displayed in these groups in the settings menu.
<br/>
<br/>
For more advanced use cases, check the [`SettingPropertyGroup`](https://github.com/mipen/ModLib/wiki/SettingPropertyGroupAttribute) attribute wiki page.

### Conclusion
The above has been a brief and simple overview on how to add your own settings class to the [SettingsDatabase](https://github.com/mipen/ModLib/wiki/SettingsDatabase) and how to enable it to be used with the Settings Menu. For more in-depth explanations of the various systems in ModLib, check their corresponding wiki pages. You can see the demo settings class that was created for this wiki page [here](https://github.com/mipen/ModLib/blob/master/DemoSettingsClass.cs).

[Back to top](#contents)
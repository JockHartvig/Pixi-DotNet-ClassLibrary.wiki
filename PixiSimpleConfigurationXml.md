**SimpleConfigurationXml** is a class for handling very simple configuration files in XML format.  

Supports reading, creating and updating simple configuration files in XML format like:
````
<?xml version="1.0" encoding="utf-8"?>
<!--XML Database.-->
<Settings>
  <ConfigItem1>Value1</Item1>
  <ConfigItem2>Value2</Item2>
</Settings>
````
**Namespace:** Pixi.Configuration

##Properties

|  Name              |  Description                                    |
|--------------------|--------------------------------|
|  FileFolder        |                                                 |
|--------------------|--------------------------------|
|  FileName          |                                                 |
|--------------------|-------------------------------                  |
|  FilePath          |                                                 |

##Methods


##Events

None.

##Exceptions

###Pixi exception thrown
**PixiConfigFileAllreadyExistException**

**PixiConfigFileNotExistException**

###-NET exceptions thrown

**System.ArgumentException** - FilePath or FileFolder not filled with a value




[Goto wiki Home](https://github.com/JockHartvig/Pixi-DotNet-ClassLibrary/wiki)
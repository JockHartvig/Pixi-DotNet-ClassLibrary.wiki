[Goto Wiki Home - Pixi DotNet ClassLibrary](https://github.com/JockHartvig/Pixi-DotNet-ClassLibrary/wiki)

DRAFT !!!!!!
I am still working on the documentation. 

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
<Table>
<tr>
<td>Name </td> <td>Description</td>
</tr>
<tr>
<td>FileFolder</td><td>Gets or sets the folder name for the config file. e.g. C:\PixiTest </td>
</tr>
<tr>
<td>FileName</td> <td>Gets or sets the file name for the config file. e.g. PixiConfig.cfg </td>
</tr>
<tr>
<td>FilePath</td><td>Read-only. Gets the physical path to the configuration file. Whenever Filename or FolderName is set, the FilePath is changed.  eg. C:\PixiTest\PixiConfig.CFG after setting both the above values.</td>
</tr>
<td>PixiConfigItems</td><td>Collection of PixiConfigItem configuration items in the configuration file.</td>
</tr>
</Table>
##Methods
<Table>
<tr>
<td>Name </td> <td>Description</td>
</tr>
<tr>
<td>CreateConfigFile()</td>Create <td></td>
</tr>
<tr>
<td>CreateConfigFile(string, string)</td> <td></td>
</tr>
<tr>
<td>ReadConfigFile()</td><td></td>
</tr>
<tr>
<td>ReadConfigFile(string, string)</td><td></td>
</tr>
<tr>
<td>SaveConfigFile()</td><td></td>
</tr>
<tr>
<td>SaveConfigFile(string, string)</td><td></td>
</tr>
<tr>
<td>GetItemValue(string)</td><td></td>
</tr>
<tr>
<td>SetItemValue(string, string)</td><td></td>
</tr>
</Table>


##Events
None.

##Exceptions
###Pixi exception thrown
<Table>
<tr>
<td>PixiConfigFileAllreadyExistException</td><td></td>
</tr>
<tr>
<td>PixiConfigFileNotExistException</td> <td></td>
</tr>
</Table>

###.NET exceptions thrown
<Table>
<tr>
<td>System.ArgumentException</td> <td>FilePath or FileFolder not filled with a value</td>
</tr>
</Table>

#Samples

##Sample 1 - Create configuration file

Code samples will come soon.
Until then ref. the GitHub unit test project.

1. Create an object of type PixiSimpleConfugartionXml.
2. Add config items to the PixiConfigItems collection.
3. Call method CreateConfigFile(filefolder,filename) or set FileFolder and FileName propreties and call method CreateConfigFile()




[Goto Wiki Home - Pixi DotNet ClassLibrary](https://github.com/JockHartvig/Pixi-DotNet-ClassLibrary/wiki)
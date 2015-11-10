[Goto Wiki Home - Pixi DotNet ClassLibrary](https://github.com/JockHartvig/Pixi-DotNet-ClassLibrary/Wiki-Home)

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
<td>FileFolder</td><td></td>
</tr>
<tr>
<td>FileName</td> <td></td>
</tr>
<tr>
<td>FilePath</td><td>Gets the physical path to the configuration file.</td>
</tr>
</Table>
##Methods
<Table>
<tr>
<td>Name </td> <td>Description</td>
</tr>
<tr>
<td>CreateConfigFile()</td><td></td>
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

##Sample 1




[Goto Wiki Home - Pixi DotNet ClassLibrary](https://github.com/JockHartvig/Pixi-DotNet-ClassLibrary/wiki)
# Installing the framework trough NuGet in Unity

You can either follow the instructions below or download a pre-configured sample application.

1. Create a new Unity application
1. Click Edit -> Project Settings -> Player
1. Change "Api Compatibility Level" from ".NET 2.0 Subset" to ".NET 2.0"
1. Click Assets -> Open C# Project
1. Create a new file named "nuget.config" in your project's solution with the following contents:
   ```xml
   <?xml version="1.0" encoding="utf-8"?>
   <configuration>
     <config>
       <add key="repositoryPath" value="Assets\Packages" />
     </config>
   </configuration>
   ```
1. Close Visual Studio
1. Click Assets -> Open C# Project again to re-open Visual Studio
1. Right click your solution, then click "Manage NuGet Packages for Solution..."
1. Click "Browse" in the top left corner
1. Search for the Accord.NET packages you would like to add (i.e. "Accord.MachineLearning")
1. Click on your application name on the right to mark its checkbox
1. Click "Install"
1. Accept the license terms

Note: In case one of the libraries you selected has installed SharpZipLib, you might want to delete the net11, SL3 and SL4 versions of this library and leave only the net20 version. Otherwise, Unity will complain saying that multiple versions of a library are being referenced in the project.



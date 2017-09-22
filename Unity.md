# Unity (Unity3d)

[Unity is a cross-platform game engine developed by Unity Technologies](https://en.wikipedia.org/wiki/Unity_(game_engine)). Since it's scripting engine is partially based on Mono, it can execute and import .NET code targeting a subset of the .NET 3.5 framework, which includes most of the Accord.NET Framework.

# Installing the Accord.NET Framework in Unity

There are two main ways to install and use the Accord.NET Framework from Unity. The first one is to download the framework's libsonly packages from the latest releases page (e.g. _Accord.NET-x.x.0-libsonly.rar_ from [https://github.com/accord-net/framework/releases](https://github.com/accord-net/framework/releases)), or install it through NuGet.

While the first approach is guaranteed to work, you might need to take care to also add all framework dependencies manually to your Unity project. If you opt to use NuGet instead, most of the dependencies should be figured out automatically by NuGet itself. However, NuGet support for Unity is experimental at the current time of writing, and your mileage may vary. 

Alternatively, you can also download a pre-existing Unity sample application that already comes with the Accord.NET Framework installed and configured and that you will be able to use as a base for your new projects.

# Installing the framework manually

To install the framework manually, perform the following steps:

### Navigate
Navigate to the [framework's releases page at https://github.com/accord-net/framework/releases](https://github.com/accord-net/framework/releases)

<img src="images/unity/manual/releases.png">

### Download
Click to download the "libsonly" .rar release to your computer;

<img src="images/unity/manual/download.png">

### Open
Click to open the file. You will see the binaries are contained inside the "Release" folder.

<img src="images/unity/manual/winrar-1.png">

### Find
Navigate to the Release\net35 folder

<img src="images/unity/manual/winrar-2.png">

### Extract
Extract the libraries that you think you might need in your application. More likely you will need: 

   - Accord.dll
   - Accord.Math.dll
   - Accord.Math.Core.dll
   - Accord.Statistics.dll
   - Accord.MachineLearning.dl
   - Accord.Imaging.dll

### Open
Open Unity 

<img src="images/unity/manual/unity-1.png">

### Create
Create a new or open an existing project

<img src="images/unity/manual/unity-2.png">

### Adjust
Make sure that your Unity project project is set to use _.NET 2.0_ instead of _.NET 2.0 Subset_ in the project's settings. For this, navigate to 

- Edit -> Project Settings -> Player 

and change the property _Api Compatibility Level_ to _.NET 2.0_ if necessary:

<img src="images/unity/manual/unity-3.png">
<img src="images/unity/manual/unity-4.png">

### Create
Now, create a folder inside your project to hold the Accord.NET libraries

<img src="images/unity/manual/unity-5.png">

### Copy
Copy them manually to your project

<img src="images/unity/manual/unity-6.png">

### Voilà
Now, open your C# project in Visual Studio, and you will see that the project will have been automatically added to your project references:

<img src="images/unity/manual/unity-7.png">
<img src="images/unity/manual/unity-8.png">




# Installing the framework through NuGet

To download the framework through NuGet, you can follow the steps below:
 
### Open
Open Unity

<img src="images/unity/manual/unity-1.png">

### Create
Create or open an existing Unity project

<img src="images/unity/manual/unity-2.png">

### Adjust
Make sure that your Unity project project is set to use _.NET 2.0_ instead of _.NET 2.0 Subset_ in the project's settings. For this, navigate to 

- Edit -> Project Settings -> Player 

and change the property _Api Compatibility Level_ to _.NET 2.0_ if necessary:

<img src="images/unity/manual/unity-3.png">
<img src="images/unity/manual/unity-4.png">

### Open
Click Assets -> Open C# Project

<img src="images/unity/manual/unity-7.png">
<img src="images/unity/nuget/vs-1.png">

### Configure
Create a new file named "nuget.config" in your project's solution with the following contents:
```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <config>
    <add key="repositoryPath" value="Assets\Packages" />
  </config>
</configuration>
```

<img src="images/unity/nuget/vs-2.png">
<img src="images/unity/nuget/vs-3.png">
<img src="images/unity/nuget/vs-4.png">
 
## Close
Close Visual Studio. This is really necessary because the nuget.config file that we have just created will not be parsed/re-interpreted unless we close Visual Studio and re-open it again.
 
### Re-open
Click Assets -> Open C# Project again to re-open Visual Studio

<img src="images/unity/nuget/vs-5.png">

### NuGet
Right click your solution, then click "Manage NuGet Packages for Solution..."

<img src="images/unity/nuget/vs-6.png">

### Browse
Click "Browse" in the top left corner

<img src="images/unity/nuget/vs-7.png">

### Search
Search for the Accord.NET packages you would like to add (i.e. "Accord.MachineLearning")

<img src="images/unity/nuget/vs-7.png">

### Check-it
Click on your application name on the right to mark its checkbox

<img src="images/unity/nuget/vs-7.png">

### Install
Click "Install"

### Accept
Accept the license terms

<img src="images/unity/nuget/vs-8.png">

### Voilà
The framework libraries should have been installed under the Assets folder and can now be used from within Unity

<img src="images/unity/nuget/vs-9.png">

### Note
Note: In case one of the libraries you selected has installed SharpZipLib, you might want to delete the net11, SL3 and SL4 versions of this library and leave only the net20 version. Otherwise, Unity will complain saying that multiple versions of a library are being referenced in the project.


# Download a sample application

A [sample application with an example Unity project can be downloaded from here]().
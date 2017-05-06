## How Does It Work

Peachpie consists of three components:
- The compiler (**peach.exe** for .NET Framework 4.6 or **Peachpie.NET.Sdk** when using [[msbuild]]) builds regular .NET assemblies with PDB information from the given PHP files.
- The runtime (**Peachpie.Runtime.dll**) containing the functionality that is required by the compiled assembly while running.
- The libraries (**Peachpie.Library.dll** and others) containing the implementation of PHP functions, classes, constants etc.

![Peachpie Compiler](https://github.com/iolevel/peachpie/wiki/img/peach-process.png)

The compiler targets both major platforms - **.NET Core** 1.1 and **Full .NET Framework** 4.6 - which makes Peachpie compiled programs available on Windows, Windows Core, Windows Phone, Linux, MacOS and platforms supported by Xamarin (Android, iOS).

# A. MSBuild

Using [[MSBuild]] project is the recommended approach of compiling source files. See the sections below for getting started with various project types.

## Before you start

- Install [.NET Core 1.1 SDK](https://www.microsoft.com/net/core) for your platform.
- Optionally - Visual Studio Code ([VSCode](https://code.visualstudio.com/) + [C# Extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode.csharp) + [Peachpie Extension](https://marketplace.visualstudio.com/items?itemName=iolevel.peachpie-vscode)) or Visual Studio 2017 ([VS2017](https://www.visualstudio.com/downloads/)).
- Create [[msbuild project file|msbuild]] within the project directory containing PHP files.

## A. 1. CommandLine .NET Core Application

1. Update [[msbuild project file|msbuild]] with following properties
```xml
<PropertyGroup>
    <OutputType>exe</OutputType>
	<TargetFramework>netcoreapp1.1</TargetFramework>
	<StartupObject>main.php</StartupObject>
</PropertyGroup>
```

2. Restore project dependencies, either in the IDE or using following command:
`dotnet restore`

3. Build the project
`dotnet build` or `msbuild /t:build project.msbuildproj`

## A. 2. Class Library

1. Update [[msbuild project file|msbuild]] with following properties
```xml
<PropertyGroup>
    <OutputType>library</OutputType>
	<TargetFrameworks>net46;netstandard1.5</TargetFrameworks>
</PropertyGroup>
```

2. Restore project dependencies, either in the IDE or using following command:
`dotnet restore`

3. Build the project
`dotnet build` or `msbuild /t:build project.msbuildproj`

## A. 3. Android/iOS App

**In progress**

## A. 4. ASP.NET Core WebSite

See [ASP.NET Core & Kestrel](https://github.com/iolevel/peachpie-samples/tree/master/web-application) sample project for more details.

## A. 5. ASP.NET WebSite

This type of projects requires you to compile Peachpie from sources to get `Peachpie.RequestHandler.dll`. Then follow the steps below:

1. Compile the PHP project as a class library targeting `net46`
```xml
<PropertyGroup>
    <OutputType>library</OutputType>
	<TargetFrameworks>net46</TargetFrameworks>
</PropertyGroup>
```

2. Copy resulting `dll`, `Peachpie.RequestHandler.dll` and other depending assemblies (`Peachpie.Runtime.dll`, `Peachpie.Library.dll`) to `/bin/` directory.

![Deploying Files on Azure](https://github.com/iolevel/peachpie/wiki/img/webserver-files.png)

3.  Configure `web.config` file in the Web Application root with following:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
  <system.webServer>
    <handlers>
      <add name="PhpHandler" path="*.php" verb="*" type="Pchp.Core.RequestHandler, Peachpie.RequestHandler" preCondition="integratedMode" />
    </handlers>
  </system.webServer>
</configuration>
```

# B. In-Memory Compilation

See [Scripting Test](https://github.com/iolevel/peachpie/blob/master/src/Tests/Peachpie.Test/Program.cs) for a sample utilization of Peachpie API.

# C. CommandLine Compiler

See [[peach.exe]] for the standa-alone compiler tool. The tool targets full .NET Framework only.

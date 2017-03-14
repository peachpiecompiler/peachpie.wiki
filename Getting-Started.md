## How Does It Work

Peachpie consists of three components:
- The compiler (*peach.exe* on .NET Framework 4.6 or *Peachpie.Compiler.Tools* NuGet package when using `project.json`) that builds regular .NET assemblies with PDB symbol information from the given PHP files.
- The runtime (**Peachpie.Runtime.dll**) containing the functionality that is required by the compiled assembly while running.
- The libraries (**Peachpie.Library.dll** and others) containing the implementation of PHP functions, classes, constants etc.

![Peachpie Compiler](https://github.com/iolevel/peachpie/wiki/img/peach-process.png)

The compiler targets two major platforms - **Full .NET Framework** 4.6 and **.NET Core** 1.0 - which makes Peachpie compiled programs available on Windows, Windows Core, Windows Phone, Linux, MacOS and platforms supported by Mono (Android, iOS).

# .NET Core (project.json)

The build process relies on a [[project.json]] file, which `dotnet` commandline utility uses to build and run the project.

1. Install [.NET Core 1.0 SDK](https://www.microsoft.com/net/core) for your platform.
2. Optionally. Install free Visual Studio Code ([VSCode](https://code.visualstudio.com/) + [C# Extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode.csharp) + [Peachpie Extension](https://marketplace.visualstudio.com/items?itemName=iolevel.peachpie-vscode)).
3. Create/modify [[project.json]] to tell `dotnet` how to build PHP code.
4. Update project dependencies with command `dotnet restore`.
5. Start your project with command `dotnet run`.

For the full tutorial on Visual Studio Code, see http://www.peachpie.io/2016/09/visualstudio-code-php.html.

## ASP.NET Core WebSite

See [ASP.NET Core & Kestrel](https://github.com/iolevel/peachpie-samples/tree/master/web-application) sample project for more details.

# Full .NET Framework

While there isn't the MSBuild support yet, you have to use command line utility [[peach.exe]] that utilizes compiler. Get the program by compiling *Peachpie* from source code by yourself:

1. Download/Clone Peachpie sources from https://github.com/iolevel/peachpie.
2. Open the compiler project with `Peachpie.sln` in *Visual Studio 2015* or newer
3. Build the `peach` project in either Debug or Release mode.
4. All the necessary output is located in `src\compiler\peach\bin\Debug\` directory.

***

See [[peach.exe]] for the command line usage.

## Example Hello World Applications for .NET Framework 4.6

## Building Hello World Command Line App

### 1. Create a simple PHP file named `hello.php`:
```php
<?php

function hello() {
    return "Hello World!";
}

echo hello();
```

### 2. Compile the file to an executable:
```shell
peach.exe hello.php
```
This will compile listed files, the first one is chosen as the entry script. The result is a `hello.exe` file.

### 3. Run the hello world:
Run the executable.
```shell
hello.exe
```

> Note, the compiled file requires `Peachpie.Runtime.dll` and `Peachpie.Library.dll`.

***

## Running on IIS Web Server

For running Peachpie-compiled programs on web servers with an integrated ASP.NET pipeline like Azure, IIS 7+ or Apache with mod_mono, compile the source program to a library (.dll) and deploy the necessary files to the web application's `Bin` folder.

### 1. Create a PHP file `index.php`:
```php
<?php

echo "Hello from Peachpie!";
```

> Note, it does not have to be `index.php`. You can create as many files as you want, in a custom directory structure.

### 2. Compile the file(s):
```shell
peach.exe /target:library /out:website.dll *.php
```

### 3. Deploy on web server:

a) Copy `website.dll`, `Peachpie.RequestHandler.dll` and additional runtime assemblies as depicted on screen below to the Web Application `Bin` directory.

![Deploying Files on Azure](https://github.com/iolevel/peachpie/wiki/img/webserver-files.png)

b) Create `web.config` file in the Web Application root with the following content:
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

### 4. Run the web application in your browser
E.g. by opening the page `http://myapp.example.org/index.php`.

***

> Note, for the full list of `peach.exe` options, see [[peach.exe]].
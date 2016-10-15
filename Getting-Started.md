## How Does It Work

Peachpie consists of three components:
- The compiler (**peach.exe** on .NET Framework 4.5 or **Peachpie.NETCore.Compiler.Tools** package on .NET Core) that builds regular .NET assemblies with PDB symbol information from given PHP files.
- The runtime (**Peachpie.Runtime.dll**) containing functionality that is required by compiled assembly while running.
- The libraries (**Peachpie.NETStandard.Library.dll** and others) containing implementation of PHP functions, classes, constants etc.

![Peachpie Compiler](https://github.com/iolevel/peachpie/wiki/img/peach-process.png)

## .NET Core App

Using Visual Studio Code, .NET Core apps can be built and run with use of NuGet packages. See [[project.json]] for the project configuration description.

For the full tutorial see http://www.peachpie.io/2016/09/visualstudio-code-php.html.

# Standard .NET Framework

To compile PHP projects on a command line to produce standard .NET assemblies with PDB, build Peachpie compiler command line tool (`peach.exe`) and compile PHP source files as follows:

## Building Peachpie Compiler

Open the compiler project with `Peachpie.sln` in *Visual Studio 2015* or newer, and build the `peach` project. All the necessary output can be found in `src\compiler\peach\bin\Debug\` directory.

***

## Building Hello World

### 1. Create a simple PHP file named `hello.php`:
```php
<?php

class MyClass {
    static function GetHello() {
        return "Hello World!";
    }
}

echo MyClass::GetHello();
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
> Note, the compiled file requires `pchpcor.dll` and `pchplib.dll`.

***

## Running on Web Server

For running peachpie compiled programs on web servers with integrated ASP.NET pipeline like Azure, IIS 7+ or Apache with mod_mono, compile the source program to library (.dll) and deploy necessary files to web application `Bin` folder.

### 1. Create a PHP file `index.php`:
```php
<?php

echo "Hello from Peachpie!";
```
> Note, it does not have to be `index.php`. You can create as many files you want, and in a directory structure.

### 2. Compile the file(s):
```shell
peach.exe /target:library /out:MyApp.dll *.php
```

### 3. Deploy on web server:

a) Copy `MyApp.dll`, `pchpcor.dll`, `pchplib.dll` and `Pchp.RequestHandler.dll` to Web Application `Bin` directory.

![Deploying Files on Azure](https://github.com/iolevel/peachpie/wiki/img/webserver-files.png)

b) Create `Web.Config` file in the Web Application root with the following content:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
  <system.webServer>
    <handlers>
      <add name="PhpHandler" path="*.php" verb="*" type="Pchp.Core.RequestHandler, Pchp.RequestHandler" preCondition="integratedMode" />
    </handlers>
  </system.webServer>
</configuration>
```

### 4. Run the web application in your browser
E.g. by opening the page `http://myapp.example.org/index.php`.

***

> Note, for the full list of `peach.exe` options, see [[peach.exe]].
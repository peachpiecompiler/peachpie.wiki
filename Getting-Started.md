## How Does It Work

Peachpie consists of three components:
- The compiler (**peach.exe** on .NET Framework 4.6 or **Peachpie.Compiler.Tools** NuGet package on .NET Core) that builds regular .NET assemblies with PDB symbol information from the given PHP files.
- The runtime (**Peachpie.Runtime.dll**) containing the functionality that is required by the compiled assembly while running.
- The libraries (**Peachpie.Library.dll** and others) containing the implementation of PHP functions, classes, constants etc.

![Peachpie Compiler](https://github.com/iolevel/peachpie/wiki/img/peach-process.png)

The compiler targets two major platforms - **Standard .NET Framework** 4.6 and **.NET Core** 1.0.

# .NET Core

The build process relies on a [[project.json]] file, which `dotnet` uses to build and run the project.

1. Install .NET Core SDK for your platform.
2. Optionally. Install an IDE like the free Visual Studio Code which supports the PHP language quite well.
3. Modify [[project.json]] within your project to tell `dotnet` how to build PHP code.
4. Start your project by typing `dotnet run`.

For the full tutorial on Visual Studio Code, see http://www.peachpie.io/2016/09/visualstudio-code-php.html.

# Standard .NET Framework

To compile PHP projects on the command line to produce standard .NET assemblies with PDB, build the Peachpie compiler command line tool [[peach.exe]] and compile PHP source files as follows:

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
> Note, the compiled file requires `Peachpie.Runtime.dll` and `Peachpie.Library.dll`.

***

## Running on Web Server

For running Peachpie-compiled programs on web servers with an integrated ASP.NET pipeline like Azure, IIS 7+ or Apache with mod_mono, compile the source program to a library (.dll) and deploy the necessary files to the web application `Bin` folder.

### 1. Create a PHP file `index.php`:
```php
<?php

echo "Hello from Peachpie!";
```
> Note, it does not have to be `index.php`. You can create as many files as you want, and in a directory structure.

### 2. Compile the file(s):
```shell
peach.exe /target:library /out:MyApp.dll *.php
```

### 3. Deploy on web server:

a) Copy `MyApp.dll`, `Peachpie.Runtime.dll`, `Peachpie.Library.dll` and `Peachpie.RequestHandler.dll` to Web Application `Bin` directory.

![Deploying Files on Azure](https://github.com/iolevel/peachpie/wiki/img/webserver-files.png)

b) Create `Web.Config` file in the Web Application root with the following content:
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
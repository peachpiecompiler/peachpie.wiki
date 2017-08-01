> This feature was introduced in Peachpie 0.6.0.

MSBuild support allows to integrate Peachpie projects with build servers, Visual Studio, Visual Studio Code, Xamarin Studio and other industry standard development tools. The core functionality defines how the source files are compiled into a DLL using the cross-platform open-source `msbuild.exe` 15.0 or newer.

Read the blog post about the msbuild introduction on [[http://www.peachpie.io/2017/04/msbuild-netcoreapp1-1.html]].

## Sample Project File

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>exe</OutputType>
    <TargetFramework>netcoreapp1.1</TargetFramework>
  </PropertyGroup>
 
  <ItemGroup>
    <Compile Include="**/*.php" />
  </ItemGroup>
 
  <ItemGroup>
    <DotNetCliToolReference Include="Peachpie.Compiler.Tools" Version="0.7.0-*" />
    <PackageReference Include="Peachpie.NET.Sdk" Version="0.7.0-*" PrivateAssets="Build" />
  </ItemGroup>

  <!-- A temporary solution, import C# Visual Studio design time targets in order to be able to load the project in Visual Studio -->   
  <PropertyGroup>
    <CSharpDesignTimeTargetsPath Condition="'$(CSharpDesignTimeTargetsPath)'==''">$(MSBuildExtensionsPath)\Microsoft\VisualStudio\Managed\Microsoft.CSharp.DesignTime.targets</CSharpDesignTimeTargetsPath>
  </PropertyGroup>
  <Import Project="$(CSharpDesignTimeTargetsPath)" Condition="Exists('$(CSharpDesignTimeTargetsPath)')" />
</Project>
```

The sample project file above should be saved as `project.msbuildproj`. It can be opened in Visual Studio 2017, Visual Studio Code, other IDEs or used from your favorite shell to build or run the project. Do not forget to run the `restore` task below before any further steps.

1. `dotnet restore project.msbuildproj`
2. `dotnet build project.msbuildproj`

## Imports

The support for compiling PHP files is added through targets defined in the referenced package `Peachpie.NET.Sdk`. The package contains the necessary targets defining the `CoreCompile` task invoking the compiler distributed in and automatically downloaded from the `Peachpie.Compiler.Tools` package. The SDK also propagates the dependencies to Peachpie Runtime packages seamlessly.

The necessary packages are downloaded by restoring the project dependencies.

`dotnet restore` or `msbuild /t:restore project.msbuildproj`

## Supported frameworks

The `TargetFramework` property can target any framework compatible Peachpie-supported frameworks - `netstandard1.5`, `net46` and higher (`netcoreapp1.0`, `netcoreapp1.1`, `netstandard1.6` etc.).

## Properties

### `LangVersion`

The `LangVersion` property specifies the PHP syntax version. This allows to target deprecated language constructs (like `&new`) that are not allowed in latest versions of PHP already.

```xml
<LangVersion>5.4</LangVersion>
```

The options are `5.4`, `5.5`, `5.6`, `7.0`, `7.1` etc.

### `ShortOpenTag`

> Available since `0.7.0-CI00200`

Short open tag syntax (`<?`) is disabled by default. To enable it set `ShortOpenTag` property to `true`.

```xml
<ShortOpenTag>true</ShortOpenTag>
```

### `PhpDocTypes`

> Available since `0.7.0-CI00299`

Allows to strongly type PHP properties, functions or function parameters using regular PHP Doc comment. This is useful for keeping backward compatibility with PHP 5 and to strongly type PHP properties.

Possible values are `None`, `FieldTypes`, `ParameterTypes`, `ReturnTypes` or `All` or their combination using vertical bar `|`. In case there is a PHP type hint, the PHPDoc type is ignored.

```xml
<PhpDocTypes>FieldTypes</PhpDocTypes>
```

Default is `None`.

> Be careful when enabling this option. Typed values cannot hold a reference.

## Multitargeting

Specifying `TargetFrameworks` property is supported. The construct allows to set more than one target framework for the project to be built.

```xml
<TargetFrameworks>netcoreapp1.1;net46</TargetFrameworks>
```
> Feature was introduced in Peachpie 0.6.0.

MSBuild support allows to integrate Peachpie projects with build servers, Visual Studio, Visual Studio Code, Xamarin Studio and other industry standard development tools. The core functionality defines how the source files are compiled into DLL using cross-platform open-source `msbuild.exe` 15.0 or newer.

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
    <DotNetCliToolReference Include="Peachpie.Compiler.Tools" Version="0.6.0-dev" />
    <PackageReference Include="Peachpie.NET.Sdk" Version="0.6.0-dev" PrivateAssets="Build" />
  </ItemGroup>

  <!-- A temporary solution, import C# Visual Studio design time targets in order to be able to load the project in Visual Studio -->   
  <PropertyGroup>
    <CSharpDesignTimeTargetsPath Condition="'$(CSharpDesignTimeTargetsPath)'==''">$(MSBuildExtensionsPath)\Microsoft\VisualStudio\Managed\Microsoft.CSharp.DesignTime.targets</CSharpDesignTimeTargetsPath>
  </PropertyGroup>
  <Import Project="$(CSharpDesignTimeTargetsPath)" Condition="Exists('$(CSharpDesignTimeTargetsPath)')" />
</Project>
```

The sample project file above should be saved as `project.msbuildproj`. It can be opened in Visual Studio 2017, Visual Studio Code, other IDEs or used from your favorite shell to build or run the project. Do not forget to run the `restore` task below before futher steps.

1. `msbuild /t:restore project.msbuildproj`
2. `msbuild /t:build project.msbuildproj`

## Imports

The support for compiling PHP files is added through targets defined in referenced package `Peachpie.NET.Sdk`. The package contains necessary targets defining `CoreCompile` task invoking the compiler distributed and automatically downloaded from `Peachpie.Compiler.Tools` package. The SDK also propagates dependencies to Peachpie Runtime packages seamlessly.

Necessary packages are downloaded by restoring the project dependencies.

`dotnet restore` or `msbuild /t:restore project.msbuildproj`

## Supported frameworks

The `TargetFramework` property can target any framework supporting Peachpie supported frameworks - `netstandard1.5`, `net46` and higher (`netcoreapp1.0`, `netcoreapp1.1`, `netstandard1.6` etc.).
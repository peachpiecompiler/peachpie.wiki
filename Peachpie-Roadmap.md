**PHP 7 compatible Compiler & Runtime**

- [x] PHP 5.4, 5.5, 5.6 Syntax
- [x] PHP 7.0, 7.1, 7.2 Syntax
- [x] Control Flow Graph & Code analysis
- [x] Compiler on top of Roslyn, semantics
- [x] Referencing .NET assemblies
- [ ] Referencing script libraries
- [x] Code generation
  * [x] Routine declaration
  * [x] Types declaration
  * [x] Statements compiler
  * [x] Method overrides, Ghost stubs
  * [ ] Destructors
- [x] Expressions (missing few operators and expressions)
- [x] Type Hierarchy and Conversions
- [x] Value copying
- [x] Value aliasing
- [x] Array access for strings
- [x] Indirect variable access
- [x] Indirect function call
- [x] Indirect class access
- [x] Variable arguments (params)
- [x] Inclusions (include, require, once)
- [x] Autoload (__autoload, spl)
- [x] Late static binding
- [x] varargs ("...")
- [x] unpacking ("...")
- [x] Anonymous classes
- [x] Traits
- [x] Closures
  * [x] C# Lambda functions
- [x] Eval
- [x] PHP Generators
- [x] Console Application
- [x] Web Application
- [x] Class Library
- [ ] PHAR support

**Tests**

- [x] Travis CI
- [x] MyGet CI
- [x] Unit tests
- [x] Comparison to PHP runtime tests

**API**

- [x] Variables
- [x] Context
  * [x] Include
  * [x] Call function
  * [x] Class instantiation
  * [x] Global variables
  * [x] Reflection
  * [x] Dynamic compilation
- [x] Peachpie NuGet packages
- [x] Error handling

**PHP Packages**

- [x] Math
- [x] Output Buffering
- [x] Variables
- [x] Strings
- [x] Arrays
- [x] Streams
- [x] Mail
- [x] Hash
- [x] File System
- [x] FileInfo
- [ ] ftp
- [ ] intl
- [x] Serialization
- [ ] Sockets
- [x] PDO
- [x] mssql
- [x] MySql
- [x] MySqli (most of the functionality)
- [x] GD2
- [ ] cURL
- [x] XML
- [x] Dom
- [x] Misc
- [x] PCRE
  * [x] PCRE syntax parser
  * [x] Modification of .NET Regex
- [ ] pthreads
- [x] Sessions
- [ ] Soap
- [x] SPL
- [x] Reflection
- [x] zlib
- [ ] Zip

**Code Performance**

- [x] .NET performance diagnostics
- [ ] Compile Regex tree in PHP code compile time
- [x] Array literals one time construction
- [x] Compile-time expression evaluation

**.NET Both-Way Interoperability**

- [x] Generating portable assemblies
- [x] Calling .NET objects from PHP
- [ ] .NET generics
- [x] Generate XML documentation
- [x] MSBuild SDK (Peachpie.NET.Sdk)
- [x] [[CLR/PHP Interoperability Overview]]

**Cross Platform Apps**

- [x] .NETCore, Mono, .NET 4.5 compatibility
- [x] Sample Apps
- [x] Sample GitHub projects
- [ ] Mobile app sample

**Web Server Integration**

- [x] ASP.NET Integrated Pipeline Request Handler
- [x] ASP.NET Core Middleware
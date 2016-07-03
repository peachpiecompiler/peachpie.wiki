Peachpie Compiler options.

|Option|Purpose|
|---|---|
|/?, /help|Displays the command line compiler options.|
|/r, /reference|References metadata from the specified assembly files.|
|/debug, /debug+|Whether to emit debugging information.|
|/debug-|Does not emit debugging information.|
|/o, /optimize, /o+, /optimize+|Whether to emit code optimized for release.|
|/nologo|Suppresses compiler copyright message.|
|/m, /main|Specifies the application entry point (.exe target only). A script file, a class with Main method, a global function or a static method.|
|/pdb|Specifies the file name and location of the .pdb file.|
|/out|Specifies the output file name. Default is a base name of file with main class or first file.|
|/t, /target|Specifies the format of the output file. Options are `exe`(default), `library`, `winexe`, `module`. `winmdobj`, `appcontainerexe`.|

### Usage
`peach.exe [options] file1 file2 wildcards ...`

### Example
* Compile a console application to an executable file.

`peach.exe /target:exe /out:myprogram.exe main.php src\*.php`

* Compile a web application to be deployed on Web Server.

`peach.exe /target:library /out:mywebapp.dll *.php`

* Compile a class library to be referenced and used from a C# project.

`peach.exe /target:library /out:mylibrary.dll *.php`
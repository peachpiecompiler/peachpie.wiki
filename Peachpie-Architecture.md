## Peachpie Components

* **[[The compiler|compiler-architecture]]** - processes source code, performs analysis steps and generates .NET assemblies (.dll or .exe).
* **[[The runtime|runtime-architecture]]** is supporting class library providing functionality needed for running generated assemblies and providing runtime context.
* **[[Libraries|libraries-architecture]]** contain definitions of functions, constants and classes available to runtime.

### Structure of generated assembly

The compiler outputs portable class libraries or executables compatible with .NET 4.5, Mono and .NET Core.

* ![](https://github.com/iolevel/peachpie/wiki/img/icon_ns.png) *namespace* -
  * ![](https://github.com/iolevel/peachpie/wiki/img/icon_class.png) *class* &lt;Script&gt;
    * ![](https://github.com/iolevel/peachpie/wiki/img/icon_method.png) Main(string[] *args*) : int
    * ![](https://github.com/iolevel/peachpie/wiki/img/icon_method.png) EnumerateConstants(Action&lt;string, PhpValue, bool&gt; *callback*)
    * ![](https://github.com/iolevel/peachpie/wiki/img/icon_method.png) EnumerateReferencedFunctions(Action&lt;string, RuntimeMethodHandle&gt; *callback*)
    * ![](https://github.com/iolevel/peachpie/wiki/img/icon_method.png) EnumerateScripts(Action&lt;string, RuntimeMethodHandle&gt; *callback*)
* ![](https://github.com/iolevel/peachpie/wiki/img/icon_ns.png) *namespace* **NS1**
  * ![](https://github.com/iolevel/peachpie/wiki/img/icon_class.png) *class* **Class1**
* ![](https://github.com/iolevel/peachpie/wiki/img/icon_ns.png) *namespace* &lt;Root&gt;
  * ![](https://github.com/iolevel/peachpie/wiki/img/icon_class.png) *class* **file1.php**
    * ![](https://github.com/iolevel/peachpie/wiki/img/icon_method.png) &lt;Main&gt;(Context *&lt;ctx&gt;*, PhpArray *&lt;locals&gt;*, object *$this*) : T
    * ![](https://github.com/iolevel/peachpie/wiki/img/icon_method.png) **function1**(Context *&lt;ctx&gt;*, ...) : T

> Declarations are compiled into the assembly as depicted above.
> - Script files (**file1.php**) are represented by respective class in namespace &lt;Root&gt;. The script body is represented by static method &lt;Main&gt;.
> - Global functions (**function1**) are compiled as static methods in its script file class. Conditionally declared functions contains a suffix.
> - Classes and interfaces (**class1**) are compiled into the same structure as defined.
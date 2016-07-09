The library is represented by a common .NET class library (.dll file). Once the library is referenced within the compilation process, containing symbols (types, functions and constants) become accessible to the compiled program. Once the library is referenced, it has to be distributed together with the compiled program. There are two types of libraries:

1. **Standard .NET class library** - its public types become available to the runtime and can be used as PHP classes.
2. **Extension library** is a .NET class library containing an assembly attribute [assembly: Pchp.Core.PhpExtension]. This tells the compiler to treat containing declarations differently.

### Extension Library

* Assembly attribute that tell the compiler to treat the assembly as an extension library.
```CSharp
[assembly: Pchp.Core.PhpExtension] 
```

* `internal` and `private` symbols won't be visible to the compiled script.

* `public class` or `public interface` become available to the compiled script as a compatible PHP class or interface even within the same namespace.
```CSharp
// Example:
public class ArrayIterator : IEnumerable, ArrayAccess, Countable  {
    // declaration of a PHP method in C#
    public virtual void foo(PhpArray array = null){ ... }

    // declaration of a class constant in C#
    public const int A_CLASS_CONSTANT = 123;

    // declaration of application-wide static field
    public static int StaticField;

    // declaration of a container containing context-static fields and constants
    // instance of such fields is created for every request separately and is thread-safe
    public class _statics {
        public readonly int ContextConstant = 789;
        public string ContextStaticField = "abc";
    }
}
```

```PHP
// Example usage in PHP:
new ArrayIterator()->foo([]);
echo ArrayIterator::$StaticField;
echo ArrayIterator::$ContextStaticField;
echo ArrayIterator::A_CLASS_CONSTANT;
echo ArrayIterator::ContextConstant;
```

* `public static class` represents a container containing declaration of global PHP functions and constants
```CSharp
// Example:
public static class MyFunctions {
    // declaration of a global PHP function 'mystrlen()'
    public static int mystrlen(string str) { return (str != null) ? str.Length : -1; }

    // declaration of a global PHP function 'myfunction()' that requires a reference to current Pchp.Core.Context representing PHP runtime.
    public static void mytostring(Context ctx, int count) { ctx.Echo(count); }

    // declaration of a global PHP constant 'MYCONST'
    public const int MYCONST = 456;

    // declaration of a global constant that is initialized dynamically
    public static readonly int MYCONST2 = Environment.OS.Version.Major;
}
```

```PHP
// Example usage in PHP:
mystrlen("");
mytostring(123);
echo MYCONST;
echo MYCONST2;
```
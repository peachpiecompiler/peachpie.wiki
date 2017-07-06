`Late Static Binding` is a PHP feature allowing to reference the type which was used within the call of the current static method. In the example below, a program can reference to `A` or `B` using a single keyword `static`.

```php
<?php

class A {
  static function make() { return new static; } }
}
class B extends A {}

A::make(); // => new A
B::make(); // => new B
```

## Compiler

The compiler analyses content of every function. When `static` keyword is used within a function, it generates an additional (hidden, synthesized, compiler-generated, implicit) parameter `PhpTypeInfo <static>`.

In the example above, the .NET signature of method `make()` would be
```C#
public static void make(Context <ctx>, PhpTypeInfo <static>)
```
Both synthesized parameters are well known to the compiler and runtime. When compiler generates code that calls such method, values for these synthesized parameters are filled by the compiler.

Occurrences of `static` within the function are translated to a specific use of the `<static>` parameter. In the example above, PHP code `new static` is lowered to a C# equivalent `<ctx>.Create(<static>)`.

## Use from C# (or another .NET language)

Since functions using late static binding have additional generated parameters, it has to be taken into account when invoking them. The parameters must not be ignored, passing `null` value would cause an exception. Runtime library (Peachpie.Runtime) provides helper methods for creating `PhpTypeInfo` from a type. Use `PhpTypeInfoExtension` helper class in order to obtain an instance of `PhpTypeInfo` to be passed into generated `<static>` parameter. Example follows:

```C#
B.make(ctx, PhpTypeInfoExtension.GetPhpTypeInfo<B>()); // ctx is an instance of Context representing current execution context
```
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

In the example above, the .NET signature of method `make()` would be `public static void make(Context <ctx>, PhpTypeInfo <static>)`. Both synthesized parameters are well known to the compiler and runtime. When compiler generates code that calls such method, values for these synthesized parameters are filled by the compiler.

Occurrences of `static` within the function are translated to a specific use of the `<static>` parameter. In the example above, PHP code `new static` is lowered to a C# equivalent `<ctx>.Create(<static>)`.
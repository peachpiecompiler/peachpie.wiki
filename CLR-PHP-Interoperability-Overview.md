This article provides overview of features allowing to pass objects between .NET (assuming C#) and PHP code, and expected behavior of such scenarios.

## (CLR) `IEnumerable`

The sample PHP code below is able to consume variety of CLR objects in addition to PHP's `array` and `Traversable`.

```php
foreach ($enumerable as $key => $value) { }
```

`$enumerable` may implement following CLR interfaces:

- `IPhpEnumerable` (Peachpie.Runtime.dll) is extended version of `IEnumerable`. Objects implementing this interface are capable of being enumerated in PHP `foreach`.
- `IDictionary`; objects implementing this interface.
- `IEnumerable<(Key, Value)>`; objects implementing `IEnumerable<>` of `ValueTuple` with two items.
- `IEnumerable<KeyValuePair<Key, Value>>`; objects implementing `IEnumerable<>` of `KeyValuePair<,>`.
- `IEnumerable` in general works with `foreach` as well. `$key` is auto-incremented starting with `0`, `$value` is the current value of enumerator.

In result, standard .NET classes like .NET arrays, `ArrayList`, `List<>`, `Dictionary<,>` or enumerators created using C# `yield` are natively supported by PHP's `foreach` construct.

## (CLR) `delegate`

PHP's concept of callables works with `string` pointing to a function name, `array` of two dimensions referring to a class and its method, classes with `__invoke` magic method or `Closure`s.

```php
print_r( $delegate($arg1, $arg2) );
```

Peachpie extends the list of callable types with any CLR `delegate` or objects implementing `IPhpCallable` interface (Peachpie.Runtime.dll).

Example C# code that passes a delegate to PHP global variable:
```csharp
Context.Globals["delegate"] = PhpValue.FromClr( new Func<string, bool>( str => str.IsNormalized() ) );
```

## (CLR) `IList`

PHP allows to access `array` and objects implementing `ArrayAccess` with square brackets as shown in the example below.

```php
echo $list[10];
```

Peachpie provides the feature for `IList` as well allowing to consume .NET arrays, `List`s and other classes in PHP.
In future the support for objects implementing `this[index]` accessors will be added.
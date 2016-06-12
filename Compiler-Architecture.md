The compiler is built on top of Roslyn - The Open-Source Microsoft Compiler Platform. As a result:

1. Most of the API and public interfaces comes from Roslyn CodeAnalysis project and can be used in the same way.
2. The compiler is able to generate most recent version of Portable Executable (PE) files and metadata. Portable assemblies are fully compatible with Mono and .NET, ready to be used on vast array of devices.

## Compilation Steps

1. Parse input arguments, determine CompilationOptions.
2. Parse source files, build array of SyntaxTree.
3. Bind SyntaxTree to Symbol representing the structure of output assembly.
4. Bind function bodies to IOperation representing Control Flow Graph (Semantics). IOperation is divided into BoundStatement and BoundExpression. Every type of operations has its class derived from IOperation.
5. Perform subsequent analysis while converging to a fixed point (FlowAnalysis). In this step, type analysis is performed and corresponding symbols are resolved - Symbols from step 3 are bound to IOperation that references them (ISemanticModel).
6. Method bodies are emitted (CodeGen). Emit of IOperation results in stream of IL OpCode.
7. Generated IL OpCode together with hierarchy of Symbol declarations are serialized to the output assembly (PEWriter).
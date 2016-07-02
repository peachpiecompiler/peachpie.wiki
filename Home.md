Welcome to the Peachpie Wiki.

***

**The page is under construction.**

# About

- what it is
- features
- project goals
- compatibility matrix
- roadmap and status
- resources (articles, tutorials, webcasts, mentions)

## Related Projects

- IDE
- Phalanger
- improved PHP web apps
- portable apps
- other references

# Using Peachpie

- [[Getting Started|getting-started]]
- download latest runtime & compiler
- building & debugging command line application
- building & debugging web application to be hosted on a web server (Azure, IIS, Apache, ...)
- building a standalone DLL
- Peachpie API
- both-way interoperability of PHP and C#

# Unique Features

- optimizing apps running on top of Peachpie
- integrating PHP with .NET
- cross-platform development, development for other devices
- customizing PHP compiler
- extending PHP language with .NET libraries
- source-less deployment
- obfuscation
- security
- async
- Unicode support

# Architecture

The project consists of three main components:
* **[[The compiler|compiler-architecture]]** process source code, performs analysis steps and generates .NET assemblies (.dll or .exe).
* **[[The runtime|runtime-architecture]]** is supporting library providing functionality needed for running generated assemblies and providing PHP runtime context API.
* **[[Libraries|libraries-architecture]]** contain definitions of functions, constants and classes available to runtime.

# Contributing

- writing test cases
- trying PHP apps with Peachpie
- profiling
- writing libraries
- donations

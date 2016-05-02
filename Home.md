# Welcome to the Embedded Torque6 in C# wiki!

This project, allows you to write your game-logic, for the Torque6 engine, in C#. Which is awesome! 
There are several ingredients that made this possible:

* The C-Interface that exposes the functionality of the Torque6 engine to the outside-world.
* The C# interop code that hooks into the Torque6 dll and allows calling the C-Interface functions.
* The C# class-hierarchy generator.

## The C-Interface
This is a bunch of functions which is hard-coded directly into the Torque6 engine. Since they could be used for any sort of scripting language or the like, it was general enough to be merged into the actual Torque6 repository! 
So you don't have to worry about this part at all, it should be kept up-to-date with the main repo, when people add new ConsoleFunctions to the engine and the like.

It consists of a few modifications to the engine, that adds hook in and out of the engine, and then this piece of code: [src/c-interface] is the layer for helpers and some of the other cool-stuff that the C-Interface does.

* [[Read more about the C-Interface|C-interface_main]]
* [[The flow from Engine to C#|Engine-To-CSharp-Flow]]

## The C# interop code
The C# interop code, is everything in the [Torque6 C#-library][torque6-lib] it hides all of the interop code, and allows for easy interaction with the engine. It also includes a huge bunch of _"proxy-classes"_ which makes hides the nasty C++ pointers and unsafe code, behind a C# class that pretends it is an instance of that C++ class.

* [[Getting started with T6#|CSharp-Getting-Started]]
* [[The T6# syntax|CSharp-Syntax]]
* [[Pros and cons of C# vs TorqueScript|Pros-And-Cons]]
* [[The flow from C# to Engine|CSharp-To-C-Flow]]

## The C# class-hierarchy generator
This is a separate tool that is located [here][C#-Generator]. It is currently undocumented, and in need of refactoring.

[src/c-interface]: https://github.com/andr3wmac/Torque6/tree/master/src/c-interface
[torque6-lib]: https://github.com/lukaspj/Torque6-Embedded-CSharp/tree/master/Torque6
[C#-Generator]: https://github.com/lukaspj/Torque6-CSharp-Generator
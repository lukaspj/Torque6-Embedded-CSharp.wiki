# Welcome to the Embedded Torque6 in C# wiki!

This project, allows you to write your game-logic, for the Torque6 engine, in C#. Which is awesome! 
There are several ingredients that made this possible:

* The C-Interface that exposes the functionality of the Torque6 engine to the outside-world.
* The C# interop code that hooks into the Torque6 dll and allows calling the C-Interface functions.
* The C# library that provides syntactic-sugar and other kinds of niceness to ease your interop with the engine.

## The C-Interface
This is a bunch of functions which is hard-coded directly into the Torque6 engine. Since they could be used for any sort of scripting language or the like, it was general enough to be merged into the actual Torque6 repository! 
So you don't have to worry about this part at all, it should be kept up-to-date with the main repo, when people add new ConsoleFunctions to the engine and the like.
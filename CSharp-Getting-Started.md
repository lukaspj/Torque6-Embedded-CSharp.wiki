# Getting started

If you look at the [SampleGame] project, you can see the barebones-example of getting the engine up-and-running.

But the gist of it is:
* Create a new C# project
* Reference the Torque6-C#-Library
* Add the Torque6 .dll to the output folder

Now, add the following to the `static void Main` method:
```C#
Torque6.Interop.Torque6.Libraries libraries = new Torque6.Interop.Torque6.Libraries
{
  Windows32bit = "Torque6_DEBUG.dll",
  Windows64bit = "Torque6_DEBUG.dll",
  Linux32bit = "Torque6_DEBUG.so",
  Linux64bit = "Torque6_DEBUG.so"
};
Torque6.Interop.Torque6.Initialize(args, libraries);
```
The `Torque6.Interop.Torque6.Initialize` method will boot-up the engine and do all the setting up of stuff and other things like that.

Then, add the following method anywhere in the code (for example it could be in a new class called _Main_):

```C#
[ScriptEntryPoint]
public static void foo() //You can call it anything
{
   Console.Print("Torque6!"); // Make sure this is the Torque6 Console, and not the System.Console class
}
```

This, is all you need to have a working Torque6 instance embedded into C#!

[SampleGame]: https://github.com/lukaspj/Torque6-Embedded-CSharp/tree/master/SampleGame